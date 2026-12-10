# Chapter 042: Task Scheduling and Scheduled Commands

A recurring task may need to run hourly, daily, or on a particular weekday. Laravel's scheduler lets you define these schedules in application code instead of maintaining many separate cron entries.

## 1. Define a scheduled command

In modern Laravel application structures, scheduled tasks are commonly defined in routes/console.php:

~~~php
use Illuminate\Support\Facades\Schedule;

Schedule::command('books:prune-drafts')
    ->daily()
    ->withoutOverlapping();
~~~

The exact schedule bootstrap location can vary by application structure and framework version. Check the installed project's console routing and official documentation.

Create a custom Artisan command:

~~~text
php artisan make:command PruneOldDrafts
~~~

Implement its handle method to find eligible records and delete or archive them. Make the operation safe to run more than once. Prefer a clear dry-run option for destructive cleanup tasks.

## 2. Install the system scheduler entry

Laravel's scheduler is usually triggered by one system cron entry that runs every minute:

~~~text
* * * * * cd /path/to/application && php artisan schedule:run >> /dev/null 2>&1
~~~

The host must use the correct project path, PHP executable, user, environment, and permissions. Managed platforms may provide their own scheduler mechanism. Verify the platform's setup instructions.

The scheduler checks which tasks are due and runs them. Long-running work should usually be dispatched to a queue instead of keeping the scheduler process busy.

## 3. Prevent overlap and coordinate servers

withoutOverlapping prevents a task from starting again while a previous execution still holds its lock. Choose an expiration appropriate for the task so a crashed process does not block the task forever.

When the same application runs on multiple servers, onOneServer can prevent duplicate scheduled execution if all instances share a supported cache store:

~~~php
Schedule::command('reports:generate')
    ->dailyAt('02:00')
    ->onOneServer()
    ->withoutOverlapping();
~~~

The task should still be idempotent. Distributed locks can expire or fail, and repeated execution should not corrupt data.

## 4. Time zones, output, and monitoring

Schedules use the configured timezone unless a task specifies one. Daylight-saving changes can make a local time occur twice or not at all. Prefer UTC when exact global timing matters and document the expected timezone.

Send command output to a log or monitoring system when it helps troubleshoot. Alert on repeated failures and check the last successful run for important jobs. Do not silently discard errors from a business-critical task.

## 5. Schedule queued jobs

For lengthy tasks, schedule the dispatch of a job:

~~~php
Schedule::job(new GenerateDailyReport())
    ->dailyAt('01:30')
    ->onOneServer();
~~~

The scheduler and the queue worker are separate processes. Both must be running for the scheduled job to complete.

## Practice

1. Schedule a command daily at 2:00 AM.
2. Prevent overlapping runs.
3. What system process triggers Laravel's scheduler?
4. When is onOneServer useful?
5. Why should scheduled work be safe to repeat?

### Answers

1. Use dailyAt('02:00').
2. Chain withoutOverlapping().
3. A system cron entry or the scheduler service provided by the hosting platform.
4. When the application is deployed on multiple servers that could otherwise run the same schedule.
5. Locks may expire or retries may occur; idempotence limits damage from duplicate execution.

## Challenge: schedule a daily report

Schedule a report job once per day, prevent duplicate execution across servers, and ensure a failed report can be retried through the queue.

### Sample answer

~~~php
Schedule::job(new GenerateDailyReport())
    ->dailyAt('01:30')
    ->onOneServer()
    ->withoutOverlapping();
~~~

Configure a queue connection and supervised worker. Store a unique report date or generation key so a retry can detect an already-completed report. Monitor scheduler invocations and queue failures. Confirm that your host runs schedule:run every minute.

## Key takeaways

- Define recurring tasks in Laravel's scheduler.
- A system cron entry or managed service must invoke the scheduler.
- Use withoutOverlapping and onOneServer where appropriate.
- Scheduled jobs and queue workers are separate processes.
- Design tasks to be safe to retry and monitor their successful completion.

## Further reading

- [Laravel task scheduling](https://laravel.com/docs/13.x/scheduling)
- [Laravel Artisan commands](https://laravel.com/docs/13.x/artisan)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
