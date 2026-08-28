# Testing coroutine failure paths

Error handling that is never exercised is a guess. Read this when writing tests for
suspend functions, ViewModels, flows, retry logic, or cancellation behaviour.

Dependencies: `kotlinx-coroutines-test`, and — for flows — `app.cash.turbine:turbine`.

## Contents

- [Test dispatcher basics](#test-dispatcher-basics)
- [Asserting a failure is translated, not leaked](#asserting-a-failure-is-translated-not-leaked)
- [Testing that cancellation is respected](#testing-that-cancellation-is-respected)
- [Flow error paths with Turbine](#flow-error-paths-with-turbine)
- [Retry and backoff without real delays](#retry-and-backoff-without-real-delays)
- [ViewModel error state](#viewmodel-error-state)

## Test dispatcher basics

Inject dispatchers rather than referencing `Dispatchers.IO` directly — a hardcoded
dispatcher is what forces tests into `Thread.sleep` and flakiness.

```kotlin
class MainDispatcherRule(
    private val dispatcher: TestDispatcher = UnconfinedTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) = Dispatchers.setMain(dispatcher)
    override fun finished(description: Description) = Dispatchers.resetMain()
}
```

`StandardTestDispatcher` (the default inside `runTest`) queues coroutines until you
advance the clock — good for asserting *ordering* and for backoff timing.
`UnconfinedTestDispatcher` runs eagerly — good for ViewModel tests where you just want
the state to have settled.

## Asserting a failure is translated, not leaked

The valuable assertion is not "it threw", it's "it produced the domain error and did not
throw":

```kotlin
@Test
fun `network failure becomes NoConnection result`() = runTest {
    val api = FakeUserApi(failWith = IOException("offline"))
    val repo = UserRepositoryImpl(api, TestDispatcherProvider(testScheduler))

    val result = repo.loadUser("42")

    assertTrue(result.isFailure)
    assertEquals(DataError.NoConnection, (result.exceptionOrNull() as DataException).error)
}
```

## Testing that cancellation is respected

This is the test that catches the single most common coroutine bug — a broad catch that
swallows `CancellationException`. It is worth writing for every repository function that
catches `Throwable`.

The trap here is asserting the wrong thing. `job.isCancelled` is `true` after
`job.cancel()` no matter what the repository did with the exception, so a test built on
it passes on broken and correct code alike. What actually distinguishes the two is
whether the code *after* the suspending call ran: if the repository swallowed the
cancellation and returned a `Result`, the assignment below it executes.

```kotlin
@Test
fun `cancellation is not swallowed`() = runTest {
    val api = FakeUserApi(delay = 10.seconds)          // never completes in test time
    val repo = UserRepositoryImpl(api, TestDispatcherProvider(testScheduler))
    var observed: Result<User>? = null

    val job = launch { observed = repo.loadUser("42") }
    advanceTimeBy(100)
    job.cancelAndJoin()

    // A swallowed CancellationException would have produced Result.failure here.
    assertNull(observed)
}
```

The same idea, asserted on the exception rather than the side effect — useful when the
suspending function has no return value to observe:

```kotlin
@Test
fun `cancellation propagates out of the repository`() = runTest {
    val repo = UserRepositoryImpl(FakeUserApi(delay = 10.seconds), dispatchers)
    val deferred = async { repo.loadUser("42") }

    advanceTimeBy(100)
    deferred.cancel(CancellationException("navigated away"))

    val thrown = assertFailsWith<CancellationException> { deferred.await() }
    assertEquals("navigated away", thrown.message)     // the original, not a wrapper
}
```

## Flow error paths with Turbine

Turbine makes the difference between "the flow emitted an error value" and "the flow
crashed" explicit, which is exactly the distinction error handling is about:

```kotlin
@Test
fun `upstream failure is emitted as error state, flow stays alive`() = runTest {
    viewModel.state.test {
        assertEquals(UiState.Loading, awaitItem())
        fakeRepo.emitFailure(IOException())
        assertEquals(UiState.Error(R.string.error_offline, retryable = true), awaitItem())
        // If .catch were missing, this would be awaitError() instead — and in
        // production it would have crashed the collector.
        cancelAndIgnoreRemainingEvents()
    }
}
```

Use `awaitError()` deliberately when the contract *is* to propagate — for example a
repository flow that should surface a programming error rather than hide it.

## Retry and backoff without real delays

`runTest` uses virtual time, so `delay` returns instantly while the scheduler records
how much time passed. That lets you assert the backoff curve itself — which is the test
that catches a "backoff" that is actually linear. Switch the jitter off so the curve is
deterministic; jitter is a production concern, not something to assert on.

Two details make this test work: `currentTime` is a property of the `TestScope`, so
capture the scope before entering the retry lambda (which has a different receiver), and
wrap the call in `runCatchingCancellable` because the last attempt is expected to throw.

```kotlin
@Test
fun `backoff grows exponentially and is bounded`() = runTest {
    val testScope = this
    var attempts = 0
    val elapsed = mutableListOf<Long>()

    val result = runCatchingCancellable {
        retryWithBackoff(
            maxAttempts = 5,
            initialDelay = 100.milliseconds,
            maxDelay = 300.milliseconds,
            jitterFactor = 0.0,
        ) {
            elapsed += testScope.currentTime
            attempts++
            throw IOException("still down")
        }
    }

    assertEquals(5, attempts)
    assertTrue(result.isFailure)
    // Doubles, then clamps at maxDelay. A linear backoff would give 100, 200, 300, 400.
    assertEquals(listOf(100L, 200L, 300L, 300L), elapsed.zipWithNext { a, b -> b - a })
}

@Test
fun `non-transient failure is not retried`() = runTest {
    var attempts = 0
    assertFailsWith<IllegalStateException> {
        retryWithBackoff { attempts++; throw IllegalStateException("bug") }
    }
    assertEquals(1, attempts)
}
```

The second test matters as much as the first: unbounded retrying of a permanent failure
is a battery and quota bug that looks like a working feature.

## ViewModel error state

```kotlin
@get:Rule val dispatcherRule = MainDispatcherRule()

@Test
fun `unexpected exception is caught by handler and does not crash`() = runTest {
    val useCase = LoadUserUseCase { error("boom") }     // simulates a bug, not a failure
    val viewModel = UserViewModel(useCase)

    viewModel.load("42")

    assertIs<UiState.Error>(viewModel.state.value)
}
```

If this test crashes the test run instead of failing an assertion, the
`CoroutineExceptionHandler` is not attached to a **root** coroutine — the most common
cause being a handler passed to a nested `launch`, where it is ignored.

## A note on `runTest` and uncaught exceptions

`runTest` fails the test if a child coroutine of the test scope fails, even one you
never joined. That is a feature: it surfaces the un-awaited `async` failures described
in the main skill. If a test passes only because you wrapped everything in
`try/catch`, check whether production code has the same blind spot.
