# Chapter 059: Search, Scout, and Search Drivers

A basic database search can use a filtered query. For large collections or richer relevance, typo tolerance, facets, and language analysis, an application may use a dedicated search engine. Laravel Scout provides an integration layer for supported search drivers.

## 1. Start with database search

For a small table, use a validated query and database index:

~~~php
$books = Book::query()
    ->where('status', 'published')
    ->where('title', 'like', '%' . $search . '%')
    ->paginate(20);
~~~

This is easy to understand, but leading-wildcard LIKE searches may not use a normal index efficiently. Measure performance and consider full-text indexes or a search engine when the product needs them.

## 2. Install and configure Scout

Install Scout according to the current Laravel documentation and choose a supported driver such as a hosted search service or a self-hosted engine. Each driver has different setup, costs, indexing behavior, and operational requirements.

Keep search credentials in deployment configuration. Never expose administrative search keys to browser code. Decide which model fields should be indexed; do not index private notes, tokens, or fields the user should not search.

## 3. Make a model searchable

A model can use the Searchable trait and define its indexed representation:

~~~php
use Laravel\Scout\Searchable;

class Book extends Model
{
    use Searchable;

    public function toSearchableArray(): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'summary' => $this->summary,
            'status' => $this->status,
        ];
    }
}
~~~

The model's saved or deleted state may be synchronized to the search index according to Scout configuration. For bulk imports or deployments, use the documented import and flush commands carefully; flushing an index deletes indexed data.

## 4. Search and filter results

Search the index:

~~~php
$books = Book::search($search)
    ->where('status', 'published')
    ->paginate(20);
~~~

Search-driver filters and syntax can vary. Always enforce authorization and visibility rules on the server. A search index can lag behind the database, so use the database as the source of truth for sensitive actions.

If the endpoint returns an API response, pass search results through an API Resource and preserve pagination metadata intentionally.

## 5. Keep indexes healthy

Search indexing is often asynchronous. Queue indexing when changes are frequent or indexing is slow. Monitor queue failures and index freshness. Rebuild indexes after changing the indexed fields or search configuration.

Do not treat search results as permission checks. Re-fetch the selected record from the database and authorize it before showing private details or performing a write.

## Practice

1. When might a dedicated search engine be useful?
2. Define which fields a Book model should index.
3. Why should an administrative search key stay server-side?
4. Why must search results still be authorized?
5. What should be monitored for asynchronous indexing?

### Answers

1. Large data sets, typo tolerance, relevance ranking, facets, or language-specific search can justify it.
2. Return only fields needed for safe search, such as ID, title, summary, and public status.
3. It could allow a client to change or inspect the search index.
4. Search indexes can contain stale or private records; permission must be checked against current application data.
5. Queue failures, indexing delays, and whether the index is current.

## Challenge: search published books safely

Build a search page that accepts a query, returns published books only, paginates results, and authorizes a selected result before private details are shown.

### Sample answer

~~~php
$validated = $request->validate([
    'q' => ['nullable', 'string', 'max:100'],
]);

$books = Book::search($validated['q'] ?? '')
    ->where('status', 'published')
    ->paginate(20);

return view('books.search', compact('books'));
~~~

The exact filter syntax depends on the configured Scout driver. Before displaying private information or updating a result, load the authoritative model and run its policy. Use a database query for small collections if a search engine is not justified.

## Key takeaways

- Database search is often enough for a small collection.
- Scout connects Eloquent models to supported search drivers.
- Index only fields that should be searchable and keep credentials private.
- Search results may be stale; authorize against the current database record.
- Monitor indexing workers and plan safe index rebuilds.

## Further reading

- [Laravel Scout](https://laravel.com/docs/13.x/scout)
- [Laravel pagination](https://laravel.com/docs/13.x/pagination)
