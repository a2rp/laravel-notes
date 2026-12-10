# Chapter 040: Jobs, Queues, Workers, Retries, and Failed Jobs

A queue moves slow or retryable work out of the web request. Examples include sending mail, resizing images, generating reports, and calling a remote API. The user can receive a response quickly while a worker processes the job in the background.

## 1. Create a job

Generate a job class:

~~~text
php artisan make:job SendBookDigest
~~~

A job can implement ShouldQueue and contain the work:

~~~php
namespace App\Jobs;

use App\Models\User;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class SendBookDigest implements ShouldQueue
{
    use Queueable;

    public function __construct(public User $user)
    {
    }

    public function handle(): void
    {
        // Build and deliver the digest.
    }
}
~~~

Laravel can serialize supported model references for queued jobs. Keep job payloads small and pass identifiers or models deliberately. Do not pass a giant collection or secret that does not need to be stored in a queue backend.

## 2. Dispatch a job

Dispatch from application code:

~~~php
SendBookDigest::dispatch($user);
~~~

You can dispatch after a transaction commits so the worker does not process a job for rolled-back data. Laravel supports after-commit dispatch behavior; configure it using the feature supported by your installed version.

Choose a queue connection in environment configuration. A database queue is simple for learning; Redis or a managed queue may be better for high throughput or distributed systems.

## 3. Run a worker

A queue worker listens for jobs:

~~~text
php artisan queue:work
~~~

A worker is a long-running process. In production, run it under a process manager or the deployment platform's worker service so it restarts after failure and during deployments. Workers should be restarted after code releases so they load the new code.

Set reasonable timeout and retry behavior for the job. The worker timeout should be shorter than the queue connection's retry-after setting to reduce duplicate execution caused by a still-running job being reserved again.

## 4. Retries, backoff, and idempotence

A job can retry after failure. You can specify attempts and backoff behavior on the job according to the framework version:

~~~php
public int $tries = 3;

public function backoff(): array
{
    return [10, 30, 60];
}
~~~

Retries mean the job may execute more than once. Make operations idempotent: running the same job again should not duplicate a payment, send repeated notifications, or corrupt data. Use unique operation keys, database constraints, provider idempotency keys, and explicit job state where needed.

## 5. Failed jobs and monitoring

Failed jobs can be stored for inspection. Configure the failed-job backend and use Artisan to view or retry failed work:

~~~text
php artisan queue:failed
php artisan queue:retry all
~~~

A retry may repeat side effects. Inspect the cause and the job's idempotence before retrying in production. Add alerts and metrics for queue length, oldest job age, failure count, and worker health.

## Practice

1. Give three examples of work suitable for a queue.
2. Generate a job class and dispatch it.
3. What process runs queue jobs?
4. Why can a retry run the same job more than once?
5. Name one way to make an external payment job safe to retry.

### Answers

1. Email delivery, image processing, report generation, or slow API calls.
2. Run php artisan make:job, implement ShouldQueue, then call JobName::dispatch(...).
3. A queue worker such as php artisan queue:work.
4. A worker may complete the side effect but fail before recording success, or a timeout may cause the job to be released.
5. Use an idempotency key with the payment provider and persist the operation's state.

## Challenge: queue a book digest safely

Create a job that sends a digest to one user, retries transient failures, and avoids sending a duplicate digest for the same user and date.

### Sample answer

~~~php
class SendBookDigest implements ShouldQueue
{
    use Queueable;

    public int $tries = 3;

    public function __construct(
        public int $userId,
        public string $digestDate,
    ) {
    }

    public function backoff(): array
    {
        return [10, 30, 60];
    }

    public function handle(): void
    {
        $user = User::findOrFail($this->userId);

        // Use a unique database record keyed by user_id and digest_date
        // so the same digest cannot be delivered twice.
        // Send through a queued notification or mail service.
    }
}
~~~

The durable uniqueness rule should live in the database or delivery provider, not only in an in-memory check. Configure a worker, monitor failures, and ensure the job contains no raw secrets.

## Key takeaways

- Jobs move slow work out of request-response handling.
- Queued work needs a running, supervised worker process.
- Retries can repeat side effects, so jobs should be idempotent.
- Configure attempts, backoff, timeouts, and failed-job storage deliberately.
- Inspect failed work before retrying it in production.

## Further reading

- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Laravel job batching](https://laravel.com/docs/13.x/queues#job-batching)
