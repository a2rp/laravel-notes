# Chapter 043: Cache Stores, Cache Tags, and Performance Patterns

A cache keeps a temporary copy of data so the application can avoid repeating expensive work. Laravel offers a common cache API with file, database, Redis, and other store options. A cache is an optimization, not the permanent source of truth.

## 1. Remember a computed result

Use Cache::remember to return a stored value or compute and store it when missing:

~~~php
use Illuminate\Support\Facades\Cache;

$popularBooks = Cache::remember('books:popular', now()->addMinutes(10), function () {
    return Book::query()
        ->where('status', 'published')
        ->orderByDesc('views')
        ->limit(10)
        ->get();
});
~~~

Choose a key that describes the result and includes any input that changes it. If the result depends on a category, locale, or user, those values may need to be part of the cache key.

## 2. Invalidate changed data

When data changes, cached values can become stale. Forget an individual key:

~~~php
Cache::forget('books:popular');
~~~

Or use a deliberate versioned key, short expiration, or cache tags when supported by the selected store. Not every cache driver supports tags. Check the capabilities of the actual production store before relying on them.

A cache invalidation plan should match the write paths. If a book's status, title, or view count changes, decide which cached pages or lists must be refreshed.

## 3. Cache safe data at the right scope

Shared cache data should not accidentally mix private user information. Include an account or tenant scope in the key, or avoid shared caching for values that contain private data.

Do not cache secrets or sensitive personal data without a clear need and appropriate controls. Cache entries may be visible to operators or persist on shared infrastructure.

## 4. Cache locks and concurrency

A cache lock can ensure that only one process computes an expensive result at a time:

~~~php
$lock = Cache::lock('report:daily', 60);

if ($lock->get()) {
    try {
        // Build the report once.
    } finally {
        $lock->release();
    }
}
~~~

Use a shared cache backend for locks across servers. Set an expiration that matches expected runtime and release locks in finally. Locks reduce duplicate work; they do not replace database constraints or transaction rules.

## 5. Measure before caching

Profile query counts, response times, and memory before adding a cache. Caching can introduce invalidation bugs and hide an inefficient query. First improve indexes, eager loading, pagination, and data selection. Cache only where measurements show a useful win.

## Practice

1. Cache a list of published books for ten minutes.
2. Remove the cached list after publishing a new book.
3. Why must a user-specific cache key include user or tenant identity?
4. What is a risk of caching every query result?
5. Name one store capability to verify before using tags.

### Answers

1. Use Cache::remember with a clear key and a ten-minute expiration.
2. Call Cache::forget for that key or use a documented invalidation strategy.
3. Otherwise one user's private data might be returned to another user.
4. Stale data, memory/storage growth, and difficult invalidation can outweigh the performance benefit.
5. Cache tags are not supported by every driver; confirm that the production cache driver supports them.

## Challenge: cache a public category page

Cache a list of published books for each category, ensure categories do not share keys, and invalidate affected data after a book changes category.

### Sample answer

~~~php
$key = 'books:category:' . $category->getKey();

$books = Cache::remember($key, now()->addMinutes(5), function () use ($category) {
    return $category->books()
        ->where('status', 'published')
        ->orderBy('title')
        ->get();
});
~~~

After assigning or removing a book from a category, forget that category's cache key. If the book can move between categories, invalidate both its previous and new category keys. If the page uses several combinations of filters, either include those filters in the key or cache a simpler shared dataset and filter safely.

## Key takeaways

- Cache expensive, measured results with clear keys and expiration.
- Invalidate cached data when its source changes.
- Include tenant or user scope in private-data keys.
- Cache locks can reduce duplicate work but require a shared supported store.
- Measure first; caching adds consistency and invalidation complexity.

## Further reading

- [Laravel cache](https://laravel.com/docs/13.x/cache)
- [Laravel database performance](https://laravel.com/docs/13.x/queries)
