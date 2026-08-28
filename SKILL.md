---
name: kotlin-coroutine-exception-handling
description: How to handle failures correctly in Kotlin coroutines and Flow on Android — exception propagation under structured concurrency, launch vs async, supervisorScope, CoroutineExceptionHandler, CancellationException safety, Flow error operators, retry with exponential backoff, and error handling in ViewModel, Repository and CoroutineWorker. Use this skill whenever the user writes or reviews suspend functions, viewModelScope/lifecycleScope code, async/await, parallel coroutines, Flow/StateFlow/SharedFlow collection, retry or backoff logic, or a CoroutineWorker — and whenever they describe a coroutine crashing the app, an exception that silently disappears, a job that got cancelled unexpectedly, a catch block that doesn't fire, or ask where to put try/catch around a suspend call. Also use for "why did my whole scope get cancelled", "should I use runCatching here", or any question about CancellationException.
---

# Exception Handling in Kotlin Coroutines

Most coroutine bugs are not exotic. They come from three misunderstandings: *who* fails
when a child fails, *where* an exception surfaces, and *that cancellation is also an
exception*. Get those three right and the rest is mechanical.

## The mental model

Structured concurrency means every coroutine has a parent, and failure travels **up**
while cancellation travels **down**. When a child fails with a non-cancellation
exception, it cancels its parent, which cancels all its other children, all the way to
the root of the scope.

That default is usually what you want — if one half of a screen's data load failed, the
other half is often pointless. When it is *not* what you want, you don't fight it with
try/catch; you change the job hierarchy with a supervisor. This is the single most
useful thing to internalize: **try/catch controls what happens inside one coroutine,
the job hierarchy controls what happens to its siblings.**

## Where an exception surfaces

This table answers most "why didn't my catch block fire" questions:

| Situation | Where the exception appears |
|---|---|
| `launch` (root of a scope) | Thrown at once → `CoroutineExceptionHandler`, else the thread's uncaught handler → **app crash** |
| `launch` (nested inside another coroutine) | Propagates to the parent; a handler installed on the *nested* builder is ignored |
| `launch` (child of `supervisorScope`) | Treated as a root: it does **not** cancel its siblings, but it is still thrown at once → handler, else crash |
| `async` (root of a scope, or a child of `supervisorScope`) | Stored in the `Deferred`, rethrown by `await()`. If you never `await()`, **it is lost silently** |
| `async` (child of a regular coroutine) | Rethrown by `await()` **and** propagated to the parent immediately — the scope dies either way |
| `coroutineScope { }` | Rethrown at the `coroutineScope` call site; catch it there |
| `withContext { }` | Rethrown at the call site like an ordinary function call |
| Inside `flow { }` / upstream operators | Delivered to the nearest downstream `catch` operator, else thrown at `collect` |
| Inside the `collect { }` lambda | Thrown at the collection site — an upstream `catch` **cannot** see it |

The row people get wrong most often is the fourth. "`async` defers its exception until
`await()`" is only true for a *root* `async`. A child `async` inside a normal `launch`
still tears down the parent the moment it fails, whether or not you ever call `await()`.

```kotlin
// Root async: safe to await inside try/catch, nothing else is cancelled.
val deferred = scope.async { api.loadUser() }      // scope built with SupervisorJob
val user = try { deferred.await() } catch (e: IOException) { null }

// Child async: the try/catch around await() will NOT save the surrounding coroutine.
scope.launch {
    val d = async { api.loadUser() }               // fails → cancels this launch too
    val user = try { d.await() } catch (e: IOException) { null }  // too late
}
```

## Choosing the scope shape

Use a plain `coroutineScope` when the results belong together — all-or-nothing. Use
`supervisorScope` (or a scope built on `SupervisorJob()`) when siblings are independent
and a partial result is still useful.

```kotlin
// All-or-nothing: if either call fails, the other is cancelled and the exception
// is rethrown here. One try/catch covers the whole unit of work.
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val profile = async { api.profile() }
    val feed = async { api.feed() }
    Dashboard(profile.await(), feed.await())
}

// Independent: a failed section degrades to null, the rest still renders.
suspend fun loadDashboardResilient(): Dashboard = supervisorScope {
    val profile = async { api.profile() }
    val feed = async { api.feed() }
    Dashboard(profile.awaitOrNull(), feed.awaitOrNull())
}
```

Under `supervisorScope` every child is a root coroutine, so **each `Deferred` must be
awaited** or its failure vanishes. This is specific to `async`: a `launch` child of a
supervisor still reports its failure to the exception handler (and crashes without one)
— it just doesn't take its siblings down. Write one small helper rather than repeating
try/catch at every call site — note that it rethrows `CancellationException`, for the
reason explained in the next section:

```kotlin
suspend fun <T> Deferred<T>.awaitCatching(): Result<T> =
    try { Result.success(await()) }
    catch (e: CancellationException) { throw e }
    catch (e: Throwable) { Result.failure(e) }

suspend fun <T> Deferred<T>.awaitOrNull(): T? = awaitCatching().getOrNull()
```

`supervisorScope` only isolates its **direct** children. Nesting a `launch { launch { } }`
inside it puts the inner coroutine back under a regular job, and a failure there still
cancels the outer one.

## CancellationException is not a failure

Cancellation is implemented as an exception, and it is the source of the nastiest
coroutine bugs, because the two most natural ways to write defensive code both swallow
it:

```kotlin
try { api.load() } catch (e: Exception) { showError() }   // also catches cancellation
val result = runCatching { api.load() }                   // also catches cancellation
```

Swallowing cancellation means a coroutine keeps running after its scope was cancelled —
after the ViewModel was cleared, after the screen was left. You get "impossible" state
updates, leaks, and errors shown for a screen the user already closed.

Three ways to stay safe, in order of preference:

```kotlin
// 1. Catch what you actually expect.
try { api.load() } catch (e: IOException) { showError() }

// 2. Rethrow cancellation explicitly.
try { api.load() }
catch (e: CancellationException) { throw e }
catch (e: Throwable) { showError() }

// 3. Re-check liveness first — the idiomatic form when you must catch broadly.
try { api.load() } catch (e: Throwable) {
    currentCoroutineContext().ensureActive()
    showError()
}
```

Because `runCatching` has no cancellation-aware variant in the standard library, define
one once and use it everywhere instead:

```kotlin
inline fun <T> runCatchingCancellable(block: () -> T): Result<T> =
    try { Result.success(block()) }
    catch (e: CancellationException) { throw e }
    catch (e: Throwable) { Result.failure(e) }
```

Cleanup in a `finally` block runs while the coroutine is already cancelled, so any
suspending call there is cancelled immediately. Wrap only the genuinely necessary bit:

```kotlin
try { stream.collectInto(buffer) }
finally { withContext(NonCancellable) { buffer.flush() } }
```

## CoroutineExceptionHandler: a safety net, not a strategy

A handler is only consulted for a **root** coroutine started with `launch`. It is
ignored on nested builders, and it never applies to `async` (whose exception belongs to
the `Deferred`). It is the last line of defense — the thing that turns a crash into a
log entry — not the place where you decide what the user sees.

```kotlin
class UserViewModel(private val repo: UserRepository) : ViewModel() {

    private val crashGuard = CoroutineExceptionHandler { _, e ->
        Log.e("UserViewModel", "Unhandled coroutine failure", e)
        crashReporter.record(e)
        _state.value = UiState.Error
    }

    fun refresh() = viewModelScope.launch(crashGuard) {
        _state.value = UiState.Loading
        _state.value = repo.loadUser()
            .fold(onSuccess = UiState::Content, onFailure = { UiState.Error })
    }
}
```

Note what carries the weight here: `repo.loadUser()` returns a `Result`, so the expected
failure (no network) is ordinary control flow that produces an error state. The handler
exists for the *unexpected* failure — the NPE in the mapping code — and its job is to
keep the app alive and get the stack trace to your crash reporter.

Handlers are installed per scope or per root coroutine, so a shared context is a good
place for the app-wide net:

```kotlin
val appScope = CoroutineScope(SupervisorJob() + Dispatchers.Default + crashGuard)
```

With a plain `Job()` instead of `SupervisorJob()`, the first failure cancels the scope
permanently and every later `launch` on it silently does nothing. Long-lived scopes
should always use `SupervisorJob`.

## Flow

Two rules cover nearly everything.

**`catch` sees only what is upstream of it.** An exception thrown inside `collect { }`
is not caught by a `catch` placed above it. Move the work into `onEach` so it becomes
upstream, or wrap the collection in try/catch:

```kotlin
repo.userFlow()
    .onEach { render(it) }        // now upstream, so catch below can see failures here
    .catch { e -> showError(e) }
    .launchIn(viewModelScope)
```

**Don't try/catch inside the `flow { }` builder around an `emit`.** That breaks
*exception transparency*: the collector's failures get caught by the producer's handler
and reported as if the producer had failed. Emit failures as values, or use the `catch`
operator:

```kotlin
// Wrong — a crash in the collector is misattributed to the producer.
flow { try { emit(load()) } catch (e: Throwable) { emit(fallback) } }

// Right — catch is transparent and only sees upstream failures.
flow { emit(load()) }.catch { emit(fallback) }
```

For `StateFlow`, remember it can never complete exceptionally, so an upstream failure
has nowhere to go through the flow. `stateIn`/`shareIn` run the upstream in a coroutine
launched in the scope you pass them, and that is where the exception lands: it fails
that coroutine in `viewModelScope`, reaching the handler or, without one, crashing the
app — while collectors see nothing at all and the screen just sits on its initial value.
Terminate errors *before* the conversion so the failure becomes a state:

```kotlin
val state: StateFlow<UiState> = repo.userFlow()
    .map<User, UiState> { UiState.Content(it) }
    .catch { emit(UiState.Error) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)
```

## Retry with exponential backoff

The retry loop in most blog posts (`delay(1000L * attempt)`) is *linear*, not
exponential, and it retries everything — including bugs that will never succeed and
cancellations that should be respected. A real backoff multiplies the delay, caps it,
retries only transient failures, and adds jitter so that a thousand clients recovering
from an outage don't hit the server in the same millisecond.

```kotlin
suspend fun <T> retryWithBackoff(
    maxAttempts: Int = 3,
    initialDelay: Duration = 500.milliseconds,
    maxDelay: Duration = 10.seconds,
    factor: Double = 2.0,
    jitterFactor: Double = 0.5,                // 0.0 disables jitter — see below
    random: Random = Random,
    isTransient: (Throwable) -> Boolean = { it is IOException },
    block: suspend () -> T,
): T {
    var delayDuration = initialDelay
    repeat(maxAttempts - 1) {
        try {
            return block()
        } catch (e: CancellationException) {
            throw e                            // never retry a cancellation
        } catch (e: Throwable) {
            if (!isTransient(e)) throw e       // a 400 will still be a 400 next time
        }
        delay(delayDuration.jittered(jitterFactor, random))
        delayDuration = (delayDuration * factor).coerceAtMost(maxDelay)
    }
    return block()                             // last attempt: let it throw
}

/** Spreads the delay over ±jitterFactor so recovering clients don't sync up. */
private fun Duration.jittered(jitterFactor: Double, random: Random): Long {
    val millis = inWholeMilliseconds
    val spread = (millis * jitterFactor).toLong()
    return millis - spread + random.nextLong(2 * spread + 1)
}
```

Injecting `random` and `jitterFactor` is not over-engineering: with `jitterFactor = 0.0`
a test can assert the exact delay curve, which is the only way to tell a real
exponential backoff from the linear one it is so often mistaken for.

For flows, `retryWhen` gives you the attempt index and the cause, so the same policy
fits in the operator chain:

```kotlin
repo.userFlow()
    .retryWhen { cause, attempt ->
        val retry = cause is IOException && attempt < 3
        if (retry) delay((500L shl attempt.toInt()).coerceAtMost(10_000L))
        retry
    }
    .catch { emit(UiState.Error) }
```

## Where to handle what, by layer

Deciding *where* matters more than deciding *how*. A rule of thumb that holds up well:

- **Data layer** — catch the exceptions this layer knows about (`IOException`,
  `HttpException`, serialization errors) and translate them into a domain type:
  `Result<T>`, or your own sealed `DataError`. Callers should not need to know you use
  Retrofit. Use `runCatchingCancellable`, not `runCatching`.
- **Domain / UseCase layer** — combine and map. Rarely catches; it passes typed failures
  through.
- **ViewModel** — turn a failure into UI state (message, retry action, empty state).
  Attach a `CoroutineExceptionHandler` as the net for what you failed to anticipate.
- **UI** — renders state. No try/catch around coroutine launches.

The payoff: the ViewModel never has a `catch (e: HttpException)`, and adding a new data
source doesn't ripple upward.

## Review checklist

When writing or reviewing coroutine code, check:

1. Does any `catch (e: Exception)`, `catch (e: Throwable)` or `runCatching` sit around a
   suspending call without rethrowing `CancellationException`?
2. Is every `async` awaited — especially under `supervisorScope`, where an un-awaited
   failure is lost?
3. Does a long-lived scope use `SupervisorJob`, so one failure doesn't kill it forever?
4. Is the `catch` operator downstream of the code that can actually fail?
5. Does a `stateIn`/`shareIn` chain terminate its errors before conversion?
6. Does retry logic distinguish transient from permanent failures, and is it bounded?
7. Is there an exception handler on the root of every scope you own, wired to crash
   reporting?

## Further reference

- `references/android-integration.md` — ViewModel, Repository, WorkManager
  (`Result.retry()` with a bounded `runAttemptCount`), lifecycle scopes and Compose.
- `references/testing.md` — testing failure paths with `runTest`, `TestScope`,
  `UnconfinedTestDispatcher`, and asserting that cancellation is propagated correctly.
