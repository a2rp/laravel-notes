# Chapter 062: Optimize Applications, Queues, and Configuration

Performance work should begin with measurement. A slow page may be caused by repeated database queries, large responses, unoptimized assets, remote services, or CPU-heavy code. Identify the bottleneck before adding caching or infrastructure.

## 1. Measure the request

Track response time, database query count, memory, queue depth, and error rates. Reproduce the slow path with realistic data. Use local profiling tools or restricted production observability; do not expose profiler output publicly.

Check whether a page loads every row, lazily accesses relationships in a loop, selects unnecessary columns, or waits on a remote service. These common issues can often be fixed before adding more servers.

## 2. Optimize database work

Eager load relationships when displaying related data. Paginate large result sets. Select only needed columns. Add indexes that match real filters and ordering. Use transactions and batch operations appropriately.

Avoid filtering millions of rows in PHP collections after loading them all. Push filtering, sorting, aggregation, and pagination into database queries where possible.

## 3. Cache framework metadata and frontend assets

Before deployment, Laravel can cache configuration, routes, and views. The optimize command runs common optimization tasks for the installed framework version:

~~~text
php artisan optimize
~~~

Build production frontend assets:

~~~text
npm run build
~~~

Install Composer dependencies with production flags and an optimized autoloader as appropriate for the deployment process. Clear or rebuild caches when configuration changes.

## 4. Move slow tasks to queues

Email, image processing, reports, and remote API calls often belong on a queue. Keep the queue worker supervised, monitor old jobs and failures, and set timeouts and retry policies. Make jobs idempotent because they can run more than once.

A queue improves response time only if worker capacity is sufficient. Monitor backlog and scale workers based on measured demand.

## 5. Cache deliberately and verify results

Caching can reduce repeated work, but stale values and invalidation bugs can make an application incorrect. Use short or appropriate expiration, clear keys on writes, scope private values by account, and measure the effect.

After each optimization, compare performance and verify that functionality, authorization, and data freshness remain correct. Keep a rollback option for risky configuration changes.

## Practice

1. Name four metrics that help diagnose a slow request.
2. Fix a relationship loop that issues a query for each row.
3. What command caches common Laravel metadata?
4. Why should a queued job be idempotent?
5. Why should performance changes be measured afterward?

### Answers

1. Response time, query count, memory, CPU, queue backlog, or error rate.
2. Eager load the relationship before rendering the collection.
3. php artisan optimize, with details depending on the installed version.
4. A retry or duplicate dispatch can execute it multiple times.
5. Measurement confirms the bottleneck improved and catches regressions or incorrect behavior.

## Challenge: optimize a slow book index

A page renders 1,000 books and queries each author separately. Improve the query, paginate it, select the needed fields, add an index based on observed filters, and explain how you would verify the result.

### Sample answer

~~~php
$books = Book::query()
    ->select(['id', 'author_id', 'title', 'status', 'created_at'])
    ->with('author:id,name')
    ->where('status', 'published')
    ->latest()
    ->paginate(25);
~~~

Add a database index only after inspecting query plans and real access patterns, perhaps a composite index on status and created_at. Compare query counts and response time before and after, inspect pagination behavior, and confirm that private or draft books remain excluded.

## Key takeaways

- Measure before optimizing.
- Eager load, paginate, select needed columns, and add targeted indexes.
- Cache framework metadata and build frontend assets for production.
- Queue slow work and monitor worker capacity.
- Recheck correctness, permissions, and data freshness after each change.

## Further reading

- [Laravel deployment optimization](https://laravel.com/docs/13.x/deployment#optimization)
- [Laravel queues](https://laravel.com/docs/13.x/queues)
- [Laravel database queries](https://laravel.com/docs/13.x/queries)
