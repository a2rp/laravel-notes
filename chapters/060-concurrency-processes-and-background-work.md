# Chapter 060: Concurrency, Processes, and Background Work

Concurrency means making progress on multiple operations during the same period. Parallelism means operations actually run at the same time. Laravel offers queue jobs for durable background work and concurrency helpers for certain short, independent tasks. Choose based on the problem.

## 1. Queue work for durable background processing

Use a queue when a task should survive the web request, retry after failure, or run on a worker:

- sending a batch of emails
- generating a report
- processing uploaded media
- calling an unreliable third-party API

Queues provide persistence, retries, monitoring, and worker control. They are usually the right starting point for business work that must not be lost.

## 2. Run independent work concurrently

Laravel's concurrency facilities can run independent closures in parallel, depending on the configured driver and the installed framework version:

~~~php
$results = Concurrency::run([
    fn () => Http::timeout(3)->get($catalogUrl)->json(),
    fn () => Http::timeout(3)->get($recommendationUrl)->json(),
]);
~~~

This can reduce total wait time when two independent services are each slow. Confirm supported drivers and serialization restrictions in the versioned documentation. Do not assume every closure can safely be sent to another process.

If work must be retried later or survive a process restart, use jobs instead of a one-request concurrency helper.

## 3. Use the Process facade for external programs

Laravel's Process facade can run external commands:

~~~php
use Illuminate\Support\Facades\Process;

$result = Process::timeout(10)->run([
    'php',
    'artisan',
    'about',
]);
~~~

Prefer an argument array rather than building a shell command string from user input. Restrict executable paths and arguments. A process should have a timeout, limited permissions, and controlled environment variables.

Never pass untrusted text into a shell command. Shell injection can let a visitor execute arbitrary programs.

## 4. Keep shared state and transactions in mind

Parallel work can race when tasks read and update the same row. Use database constraints, transactions, locks, or a queue partition strategy where appropriate. Avoid sharing a non-thread-safe database connection or mutable object across concurrent tasks.

External APIs may impose rate limits, and concurrent calls can amplify load. Bound concurrency and use timeouts, retries, circuit-breaker behavior, and idempotency where needed.

## 5. Test and observe parallel work

Concurrency can make failures harder to reproduce. Keep operations independent, log correlation identifiers, and test success, timeout, and partial failure behavior. If one parallel operation fails, define whether the whole request fails, returns partial results, or uses a fallback.

For important workloads, queue metrics and durable job records are often more useful than executing everything in a web process.

## Practice

1. Choose queues or a short concurrency helper for a report that must retry overnight.
2. What kind of task benefits from concurrent external requests?
3. Why should Process receive an argument array?
4. Name two risks of parallel writes to shared data.
5. What should happen if one of two concurrent services times out?

### Answers

1. Use a queue because the work needs retries and should survive the request.
2. Independent, latency-bound requests that can safely run at the same time.
3. It avoids shell parsing and reduces command injection risk.
4. Race conditions, stale reads, conflicting updates, and duplicate side effects.
5. The application should follow a defined policy: fail, return partial results, or use a safe fallback.

## Challenge: fetch two independent summaries

Fetch data from two independent services concurrently with strict timeouts. If either fails, return a clear degraded response without leaking exception details. Explain when this should instead be a queued job.

### Sample answer

~~~php
try {
    [$catalog, $recommendations] = Concurrency::run([
        fn () => Http::timeout(3)->get($catalogUrl)->throw()->json(),
        fn () => Http::timeout(3)->get($recommendationsUrl)->throw()->json(),
    ]);

    return response()->json([
        'catalog' => $catalog,
        'recommendations' => $recommendations,
    ]);
} catch (Throwable $exception) {
    Log::warning('Summary services unavailable', [
        'request_id' => $request->header('X-Request-Id'),
    ]);

    return response()->json([
        'message' => 'Some information is temporarily unavailable.',
    ], 503);
}
~~~

This simplified example fails as a unit. A product could instead return partial results. If the data can be generated later, requires retries, or should survive request failure, dispatch a queued job.

## Key takeaways

- Use queues for durable, retryable background work.
- Use concurrency for independent operations when reducing latency matters.
- Put timeouts and failure policies on external work.
- Avoid shell command strings built from user input.
- Protect shared state from races and test partial failures.

## Further reading

- [Laravel concurrency](https://laravel.com/docs/13.x/concurrency)
- [Laravel processes](https://laravel.com/docs/13.x/processes)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
