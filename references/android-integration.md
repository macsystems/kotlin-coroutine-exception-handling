# Android integration

Layer-by-layer patterns for coroutine failures in an Android app. Read this when the
code involves a Repository, a ViewModel, a lifecycle scope, Compose, or WorkManager.

## Contents

- [Repository: translate exceptions into a domain type](#repository-translate-exceptions-into-a-domain-type)
- [ViewModel: turn failures into UI state](#viewmodel-turn-failures-into-ui-state)
- [Lifecycle scopes and Compose](#lifecycle-scopes-and-compose)
- [WorkManager and CoroutineWorker](#workmanager-and-coroutineworker)
- [Work that must outlive the screen](#work-that-must-outlive-the-screen)

## Repository: translate exceptions into a domain type

The data layer is the only layer that should know about Retrofit, Room or Ktor. Catch
what those libraries throw and hand upward something the rest of the app can reason
about. A typed error beats a raw `Throwable`, because the ViewModel can then map every
case to a message without a `when` over exception classes it shouldn't know.

```kotlin
sealed interface DataError {
    data object NoConnection : DataError
    data object Unauthorized : DataError
    data class Server(val code: Int) : DataError
    data class Unknown(val cause: Throwable) : DataError
}

class UserRepositoryImpl(
    private val api: UserApi,
    private val dispatchers: DispatcherProvider,
) : UserRepository {

    override suspend fun loadUser(id: String): Result<User> =
        withContext(dispatchers.io) {
            try {
                Result.success(api.getUser(id).toDomain())
            } catch (e: CancellationException) {
                throw e
            } catch (e: IOException) {
                Result.failure(DataException(DataError.NoConnection, e))
            } catch (e: HttpException) {
                val error = when (e.code()) {
                    401 -> DataError.Unauthorized
                    else -> DataError.Server(e.code())
                }
                Result.failure(DataException(error, e))
            } catch (e: Throwable) {
                Result.failure(DataException(DataError.Unknown(e), e))
            }
        }
}
```

Two details that matter more than they look:

- `withContext(dispatchers.io)` inside the repository, not at the call site. The caller
  shouldn't have to know that this function blocks. Injecting the dispatcher (rather
  than hardcoding `Dispatchers.IO`) is what makes the failure paths testable.
- The `CancellationException` rethrow comes **first**. Without it, cancelling the screen
  turns into a fake "Unknown error" that the ViewModel then renders.

For flows, do the same translation with operators:

```kotlin
override fun observeUser(id: String): Flow<Result<User>> =
    userDao.observe(id)
        .map { Result.success(it.toDomain()) }
        .catch { emit(Result.failure(DataException(DataError.Unknown(it), it))) }
        .flowOn(dispatchers.io)
```

## ViewModel: turn failures into UI state

A ViewModel has exactly two jobs when something fails: put the screen into a state that
explains it, and offer a way forward.

```kotlin
class UserViewModel(
    private val loadUser: LoadUserUseCase,
) : ViewModel() {

    private val _state = MutableStateFlow<UiState>(UiState.Loading)
    val state: StateFlow<UiState> = _state.asStateFlow()

    private val crashGuard = CoroutineExceptionHandler { _, e ->
        Log.e(TAG, "Unhandled failure in UserViewModel", e)
        Firebase.crashlytics.recordException(e)
        _state.value = UiState.Error(message = R.string.error_generic, retryable = true)
    }

    fun load(id: String) = viewModelScope.launch(crashGuard) {
        _state.value = UiState.Loading
        _state.value = loadUser(id).fold(
            onSuccess = { UiState.Content(it) },
            onFailure = { it.toUiState() },
        )
    }
}

private fun Throwable.toUiState(): UiState.Error = when ((this as? DataException)?.error) {
    DataError.NoConnection -> UiState.Error(R.string.error_offline, retryable = true)
    DataError.Unauthorized -> UiState.Error(R.string.error_session_expired, retryable = false)
    is DataError.Server -> UiState.Error(R.string.error_server, retryable = true)
    else -> UiState.Error(R.string.error_generic, retryable = true)
}
```

The handler catches only what you failed to anticipate — a bug in `toDomain()`, an
NPE in mapping. If your handler is doing the *routine* error work, the failure wasn't
modelled properly one layer down.

`viewModelScope` is built on a `SupervisorJob`, so one failed `launch` does not disable
the others. But it is only a supervisor at the top level: children of a single `launch`
still cancel each other, which is exactly what you want for one screen-load operation.

### Concurrent loads on one screen

```kotlin
fun loadScreen() = viewModelScope.launch(crashGuard) {
    supervisorScope {
        val header = async { loadHeader() }
        val items = async { loadItems() }
        _state.value = UiState.Content(
            header = header.awaitOrNull(),           // section degrades independently
            items = items.awaitOrNull().orEmpty(),
        )
    }
}
```

## Lifecycle scopes and Compose

- `lifecycleScope.launch` in a Fragment is cancelled when the view is destroyed, so
  cancellation-swallowing catches there cause updates on a dead view hierarchy.
- Collect UI state with `repeatOnLifecycle(Lifecycle.State.STARTED)` — collection is
  cancelled and restarted around backgrounding, which means the flow's error path can
  run more than once. Errors must be idempotent state, not one-shot side effects.
- In Compose, `LaunchedEffect` and `rememberCoroutineScope` scopes are cancelled on
  recomposition/leaving composition. One-shot events (a snackbar for a failure) belong
  in a `Channel`/`SharedFlow` consumed once, not in `StateFlow` that would replay the
  error after every rotation.

```kotlin
LaunchedEffect(Unit) {
    viewModel.events.collect { event ->
        when (event) {
            is Event.ShowError -> snackbarHostState.showSnackbar(event.message)
        }
    }
}
```

## WorkManager and CoroutineWorker

`CoroutineWorker.doWork()` that lets an exception escape is recorded as
`Result.failure()` — the work is finished, permanently, with no retry. Decide explicitly,
and bound the retries: `Result.retry()` on its own will retry forever within
WorkManager's backoff policy, which drains battery and hammers a server that is already
down.

```kotlin
class SyncWorker(
    ctx: Context,
    params: WorkerParameters,
    private val repo: SyncRepository,
) : CoroutineWorker(ctx, params) {

    override suspend fun doWork(): Result = try {
        repo.sync()
        Result.success()
    } catch (e: CancellationException) {
        throw e                                  // WorkManager owns cancellation
    } catch (e: IOException) {
        if (runAttemptCount >= MAX_ATTEMPTS) {
            Log.w(TAG, "Giving up after $runAttemptCount attempts", e)
            Result.failure()
        } else {
            Result.retry()                       // transient: try again later
        }
    } catch (e: Throwable) {
        Firebase.crashlytics.recordException(e)
        Result.failure()                         // a bug won't fix itself on retry
    }

    private companion object {
        const val MAX_ATTEMPTS = 5
        const val TAG = "SyncWorker"
    }
}
```

The delay between retries is not the worker's business — it's configured on the request,
where WorkManager applies real exponential backoff with its own jitter:

```kotlin
val request = OneTimeWorkRequestBuilder<SyncWorker>()
    .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
    .build()
```

Which means: do **not** put a `retryWithBackoff` loop *and* `Result.retry()` around the
same operation. Pick one. Inside a worker, prefer WorkManager's — it survives process
death and respects constraints; an in-process retry loop does neither.

`setForeground` for long work, and note that a worker cancelled by the system (constraint
lost, `stopWork`) gets its coroutine cancelled — so the `finally` cleanup rules from the
main skill apply here too.

## Work that must outlive the screen

Anything that must complete even if the user navigates away — uploading a draft, posting
an analytics batch — must not run in `viewModelScope`. Use an application-scoped scope
with a `SupervisorJob` and a handler, injected as a dependency:

```kotlin
@Provides @Singleton @ApplicationScope
fun provideApplicationScope(dispatchers: DispatcherProvider): CoroutineScope =
    CoroutineScope(SupervisorJob() + dispatchers.default + crashReportingHandler)
```

The ViewModel then delegates rather than launching: `repo.enqueueUpload(draft)`, where
the repository owns the scope. This keeps "who cancels this" answerable by reading the
call site — which is the property that makes structured concurrency worth the effort.
