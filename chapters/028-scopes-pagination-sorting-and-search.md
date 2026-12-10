# Chapter 028: Scopes, Pagination, Sorting, and Search

A listing page often needs filters, ordering, search, and pagination. Eloquent scopes give names to reusable query conditions. Pagination limits how many rows are loaded for a page, while sorting and search help visitors find the right records.

## 1. Reusable local scopes

A local scope belongs on the model and names a useful filter:

~~~php
use Illuminate\Database\Eloquent\Builder;

public function scopePublished(Builder $query): void
{
    $query->where('status', 'published');
}
~~~

Use the scope in a query:

~~~php
$books = Book::published()->latest()->get();
~~~

A parameterized scope can reuse a category filter:

~~~php
public function scopeInCategory(Builder $query, int $categoryId): void
{
    $query->whereHas('categories', fn (Builder $query) =>
        $query->whereKey($categoryId)
    );
}
~~~

Scopes should describe reusable query behavior. Avoid making a scope silently load large relationships or perform unrelated side effects.

## 2. Paginate results

Use paginate for page-number navigation:

~~~php
$books = Book::query()
    ->latest()
    ->paginate(20);
~~~

In Blade, render the links:

~~~blade
{{ $books->links() }}
~~~

If your query uses filters from the query string, append them to generated links:

~~~php
$books = Book::query()
    ->when($request->filled('status'), fn ($query) =>
        $query->where('status', $request->input('status'))
    )
    ->paginate(20)
    ->withQueryString();
~~~

Simple pagination avoids the total-row count and can be more efficient, but it does not show total pages. Cursor pagination can be better for very large or frequently changing result sets when the ordering is stable and unique.

## 3. Search across fields

Group OR conditions inside a closure so they do not escape the intended filter:

~~~php
$search = $request->input('search');

$query->when($search, function ($query, $search) {
    $query->where(function ($query) use ($search) {
        $query->where('title', 'like', '%' . $search . '%')
            ->orWhere('summary', 'like', '%' . $search . '%');
    });
});
~~~

Without the grouping, an OR condition can accidentally bypass the status filter. Parameter binding protects the search value from SQL injection. For large text collections, a database full-text index or dedicated search service may be more appropriate than LIKE.

## 4. Validate sort and filter inputs

Restrict filters and sort columns to known choices:

~~~php
$validated = $request->validate([
    'status' => ['nullable', 'in:draft,published,archived'],
    'sort' => ['nullable', 'in:title,created_at'],
    'direction' => ['nullable', 'in:asc,desc'],
]);

$sort = $validated['sort'] ?? 'created_at';
$direction = $validated['direction'] ?? 'desc';

$books = Book::query()
    ->when(
        $validated['status'] ?? null,
        fn ($query, $status) => $query->where('status', $status),
    )
    ->orderBy($sort, $direction)
    ->paginate(15)
    ->withQueryString();
~~~

Do not pass arbitrary query parameters into orderBy. Identifiers such as column names are not ordinary bound values.

## 5. Build a focused index action

Keep the controller readable by validating input, composing query clauses, and returning the view:

~~~php
public function index(Request $request): View
{
    $filters = $request->validate([
        'status' => ['nullable', 'in:draft,published,archived'],
        'search' => ['nullable', 'string', 'max:100'],
        'sort' => ['nullable', 'in:title,created_at'],
        'direction' => ['nullable', 'in:asc,desc'],
    ]);

    $books = Book::query()
        ->when($filters['status'] ?? null, fn ($query, $status) =>
            $query->where('status', $status)
        )
        ->when($filters['search'] ?? null, function ($query, $search) {
            $query->where('title', 'like', '%' . $search . '%');
        })
        ->orderBy($filters['sort'] ?? 'created_at', $filters['direction'] ?? 'desc')
        ->paginate(15)
        ->withQueryString();

    return view('books.index', compact('books', 'filters'));
}
~~~

For more complex search, extract query-building logic into a scope or dedicated filter object.

## Practice

1. Add a published scope to Book.
2. Paginate books 20 at a time.
3. Keep query-string filters on pagination links.
4. Restrict sort columns to title and created_at.
5. Explain why an OR search should be grouped.

### Answers

1. Add scopePublished(Builder $query) and filter status to published.
2. Call paginate(20).
3. Call withQueryString() on the paginator.
4. Validate sort with an in rule or use an explicit allowlist before orderBy.
5. Without grouping, OR may match rows that should have been excluded by another condition such as status.

## Challenge: create a searchable book index

Implement status filtering, title search, safe sorting, 15-row pagination, and persistent query parameters. Show a search field and pagination controls in Blade.

### Sample answer

Controller:

~~~php
$filters = $request->validate([
    'status' => ['nullable', 'in:draft,published,archived'],
    'search' => ['nullable', 'string', 'max:100'],
    'sort' => ['nullable', 'in:title,created_at'],
]);

$books = Book::query()
    ->when($filters['status'] ?? null, fn ($query, $status) =>
        $query->where('status', $status)
    )
    ->when($filters['search'] ?? null, fn ($query, $search) =>
        $query->where('title', 'like', '%' . $search . '%')
    )
    ->orderBy($filters['sort'] ?? 'title')
    ->paginate(15)
    ->withQueryString();
~~~

Blade:

~~~blade
<form method="GET" action="{{ route('books.index') }}">
    <label for="search">Search titles</label>
    <input id="search" name="search" value="{{ request('search') }}">
    <button type="submit">Search</button>
</form>

@foreach ($books as $book)
    <p>{{ $book->title }}</p>
@endforeach

{{ $books->links() }}
~~~

Add a status select if needed, validate it on the server, and consider escaping LIKE wildcard characters if search should treat them literally.

## Key takeaways

- Local scopes name reusable query filters.
- Pagination avoids loading an entire table into a page.
- withQueryString preserves filters in pagination links.
- Validate sort keys and directions with a fixed allowlist.
- Group OR search terms so they do not bypass other query conditions.

## Further reading

- [Laravel Eloquent local scopes](https://laravel.com/docs/13.x/eloquent#local-scopes)
- [Laravel pagination](https://laravel.com/docs/13.x/pagination)
- [Laravel query builder](https://laravel.com/docs/13.x/queries)
