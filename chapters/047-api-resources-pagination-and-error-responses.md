# Chapter 047: API Resources, Pagination, and Error Responses

An Eloquent model can contain internal fields that should not be returned to a client. API Resources give each endpoint an explicit response shape. They also help keep API output consistent as models and database schemas change.

## 1. Create a resource

Generate a resource:

~~~text
php artisan make:resource BookResource
~~~

Define the fields clients are allowed to receive:

~~~php
namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class BookResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'summary' => $this->summary,
            'status' => $this->status,
            'author' => new AuthorResource($this->whenLoaded('author')),
        ];
    }
}
~~~

Use whenLoaded so the resource does not unexpectedly query the relationship. If the relationship was not eager-loaded, the field can be omitted or handled according to the API contract.

Return one resource:

~~~php
return new BookResource($book);
~~~

Return a collection:

~~~php
return BookResource::collection($books);
~~~

## 2. Eager load relationships for the response

Load the relation needed by the resource:

~~~php
$books = Book::query()
    ->where('status', 'published')
    ->with('author')
    ->latest()
    ->paginate(20);

return BookResource::collection($books);
~~~

When a paginator is passed to a resource collection, Laravel includes pagination metadata and links. Document the page size and any filters so clients can navigate the collection.

Avoid returning entire related models. Create a separate resource for the author and expose only the fields the API needs.

## 3. Use consistent response structure

A collection commonly contains a data array and pagination metadata. A single resource commonly has a data wrapper. Consistency makes clients easier to write.

Do not include database-only fields such as internal moderation notes, reset tokens, hidden flags, or encrypted credentials. An API resource is a boundary: update it deliberately when the public contract changes.

## 4. Validation and errors

For JSON requests that expect JSON, Laravel returns structured validation errors and an appropriate status code. Include Accept: application/json in client requests and test the API behavior.

An error response should expose a stable message and field errors where appropriate, not a stack trace, SQL query, or secret. For application-level errors, use status codes that convey whether the request was unauthenticated, forbidden, not found, invalid, or unavailable.

Avoid changing the response envelope casually in a public API. If clients rely on it, version or document breaking changes.

## 5. Test the API contract

Feature tests should verify both status and response structure:

~~~php
$response = $this->getJson(route('api.books.index'));

$response->assertOk()
    ->assertJsonStructure([
        'data' => [
            '*' => ['id', 'title', 'status'],
        ],
        'links',
        'meta',
    ]);
~~~

Test forbidden and invalid cases, not only successful requests. Ensure private model fields are absent from the response.

## Practice

1. Create a resource that returns a book's id, title, and status only.
2. Eager load author and include a limited author representation.
3. Return a paginated resource collection.
4. Name three statuses an API should distinguish.
5. Why is serializing an entire model risky?

### Answers

1. Implement toArray with only the approved keys.
2. Use with('author') and an AuthorResource that exposes approved fields.
3. Pass a paginator to BookResource::collection.
4. Unauthenticated, forbidden, not found, invalid input, and server failure are examples.
5. A model may gain private fields later, causing accidental data exposure and an unstable client contract.

## Challenge: build a safe paginated endpoint

Return only published books, paginate them, eager load authors, expose a limited response shape, and write a test that confirms internal notes are not returned.

### Sample answer

Controller:

~~~php
public function index(): AnonymousResourceCollection
{
    $books = Book::query()
        ->where('status', 'published')
        ->with('author')
        ->latest()
        ->paginate(20);

    return BookResource::collection($books);
}
~~~

Resource excerpt:

~~~php
return [
    'id' => $this->id,
    'title' => $this->title,
    'author' => new AuthorResource($this->whenLoaded('author')),
];
~~~

Test:

~~~php
$response = $this->getJson(route('api.books.index'));

$response->assertOk()
    ->assertJsonMissingPath('data.0.internal_notes')
    ->assertJsonStructure(['data', 'links', 'meta']);
~~~

Also verify that draft books are excluded and that unauthenticated or unauthorized requests receive the expected response.

## Key takeaways

- API Resources define exactly which fields leave the application.
- Use separate resources for related models and eager load required relationships.
- Paginated resource collections include navigation metadata.
- Keep error responses stable and free of internal details.
- Test status codes, shape, pagination, permissions, and sensitive-field omission.

## Further reading

- [Laravel API resources](https://laravel.com/docs/13.x/eloquent-resources)
- [Laravel pagination](https://laravel.com/docs/13.x/pagination)
- [Laravel HTTP tests](https://laravel.com/docs/13.x/http-tests)
