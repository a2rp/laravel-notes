# Chapter 026: Query Builder, Filtering, and Safe Parameter Binding

Laravel's query builder creates database queries through a fluent PHP interface. It is useful when a query does not need a full Eloquent model or when you want explicit control over selected columns, joins, and aggregates.

## 1. Build a query step by step

Import the DB facade and query a table:

~~~php
use Illuminate\Support\Facades\DB;

$books = DB::table('books')
    ->select('id', 'title', 'status')
    ->where('status', 'published')
    ->orderBy('title')
    ->get();
~~~

The builder sends values as bound parameters. This prevents a visitor's value from being interpreted as SQL syntax.

Use where methods to express common comparisons:

~~~php
$query = DB::table('books')
    ->where('status', 'published')
    ->where('created_at', '>=', now()->subMonth());
~~~

The get method executes and returns a collection. Other terminal methods include first, value, count, exists, and paginate depending on the query and framework version.

## 2. Filter optional request inputs

Apply only filters that the visitor supplied:

~~~php
$query = DB::table('books');

if ($request->filled('status')) {
    $query->where('status', $request->string('status')->toString());
}

if ($request->filled('search')) {
    $search = $request->string('search')->toString();

    $query->where('title', 'like', '%' . $search . '%');
}

$books = $query->orderBy('title')->paginate(20);
~~~

Validation should restrict status to allowed values. A bound search value is safe from SQL injection, but wildcard characters such as percent and underscore still have pattern meaning in LIKE. Escape them if the product expects literal substring search.

## 3. Sort only by allowlisted columns

Query values can be parameterized, but SQL identifiers such as column names and sort directions cannot be treated like normal values. Never pass an arbitrary query-string value directly to orderBy.

Use an allowlist:

~~~php
$allowedSorts = ['title', 'created_at', 'status'];
$sort = $request->query('sort');

if (! in_array($sort, $allowedSorts, true)) {
    $sort = 'title';
}

$books = DB::table('books')
    ->orderBy($sort)
    ->paginate(20);
~~~

Validate the direction separately against asc and desc. An allowlist is safer and clearer than trying to sanitize arbitrary SQL identifiers.

## 4. Joins and aggregates

A join can retrieve matching data from related tables:

~~~php
$rows = DB::table('books')
    ->join('authors', 'books.author_id', '=', 'authors.id')
    ->select('books.title', 'authors.name as author_name')
    ->orderBy('books.title')
    ->get();
~~~

Count records with an aggregate:

~~~php
$publishedCount = DB::table('books')
    ->where('status', 'published')
    ->count();
~~~

When using joins, qualify column names to avoid ambiguity. Eloquent relationships may be simpler when you need model behavior; use the query builder when a direct row result is a better fit.

## 5. Raw expressions require care

The query builder provides raw methods for database expressions. Never concatenate untrusted input into a raw SQL string. Use parameter placeholders for values, and prefer ordinary builder methods whenever possible.

Large result sets should be processed with chunking or lazy iteration rather than loading every row into memory. If rows are updated while iterating, choose a strategy that avoids skipping or repeating records.

## Practice

1. Select published books ordered by title.
2. Add an optional title search.
3. Restrict sorting to title, status, or created_at.
4. Explain why parameter binding does not make a visitor-provided sort column safe.
5. Count all published books.

### Answers

1. Chain where('status', 'published') and orderBy('title').
2. If search is filled, add a bound where on title with a LIKE pattern.
3. Check the requested name against a fixed allowlist before calling orderBy.
4. Column names are SQL identifiers, not bound values; choose identifiers from trusted options.
5. Use DB::table('books')->where('status', 'published')->count().

## Challenge: build a safe library filter

Accept an optional status, search string, sort key, and direction. Validate status and direction, use a fixed sort allowlist, paginate results, and never concatenate the raw user input into SQL.

### Sample answer

~~~php
$validated = $request->validate([
    'status' => ['nullable', 'in:draft,published,archived'],
    'search' => ['nullable', 'string', 'max:100'],
    'sort' => ['nullable', 'in:title,status,created_at'],
    'direction' => ['nullable', 'in:asc,desc'],
]);

$query = DB::table('books');

if (! empty($validated['status'])) {
    $query->where('status', $validated['status']);
}

if (! empty($validated['search'])) {
    $query->where('title', 'like', '%' . $validated['search'] . '%');
}

$sort = $validated['sort'] ?? 'title';
$direction = $validated['direction'] ?? 'asc';

$books = $query->orderBy($sort, $direction)->paginate(20);
~~~

The values in where clauses are bound by the query builder. The sort column and direction are safe because validation restricts them to fixed choices. If wildcard characters should be literal, escape them according to the database's LIKE rules.

## Key takeaways

- The query builder provides readable SQL construction without model behavior.
- Bound parameters protect values in where conditions from SQL injection.
- SQL identifiers and sort directions must come from an allowlist.
- Validate optional filters and paginate results intended for a page.
- Avoid raw SQL string concatenation with user input.

## Further reading

- [Laravel query builder](https://laravel.com/docs/13.x/queries)
- [Laravel pagination](https://laravel.com/docs/13.x/pagination)
