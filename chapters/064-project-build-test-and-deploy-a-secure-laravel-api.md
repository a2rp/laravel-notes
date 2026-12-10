# Chapter 064: Project, Build, Test, and Deploy a Secure Laravel API

This capstone combines API routes, Sanctum, validation, resources, policies, pagination, rate limits, HTTP tests, and deployment. Build a private reading-list API where authenticated users manage their own books and public clients can browse published titles.

## 1. Define the API contract

Document endpoints before coding:

- GET /api/books: list published books with pagination and optional search.
- GET /api/books/{book}: show a published book.
- POST /api/books: create a book for the authenticated user.
- PATCH /api/books/{book}: update an owned book.
- DELETE /api/books/{book}: delete an owned book.

Define fields, validation rules, response shape, status codes, and authentication requirements. Do not expose internal notes or private drafts to public clients.

## 2. Add routes and authorization

Use Sanctum middleware for private writes and a policy for ownership:

~~~php
Route::get('/books', [BookController::class, 'index']);
Route::get('/books/{book}', [BookController::class, 'show']);

Route::middleware('auth:sanctum')->group(function () {
    Route::post('/books', [BookController::class, 'store']);
    Route::patch('/books/{book}', [BookController::class, 'update']);
    Route::delete('/books/{book}', [BookController::class, 'destroy']);
});
~~~

The controller must authorize update and delete operations. A token ability can further limit a token's scope, but a policy must still decide whether its user owns the specific book.

## 3. Validate and create data

Use a Form Request for writes:

~~~php
public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:160'],
        'summary' => ['nullable', 'string', 'max:5000'],
        'status' => ['required', 'in:draft,published'],
    ];
}
~~~

Create through the current user's relationship:

~~~php
$book = $request->user()->books()->create($request->validated());
~~~

The user ID comes from the authenticated identity, never from the request body. Decide whether a user is allowed to publish immediately or whether publishing needs a separate ability.

## 4. Return resource responses

Use an API Resource to expose approved fields:

~~~php
return [
    'id' => $this->id,
    'title' => $this->title,
    'summary' => $this->summary,
    'status' => $this->status,
];
~~~

For the public index, filter to published books, validate search and sort values, eager load any required relations, and paginate results. Return 201 when creating a record. Return no content after deletion if that is the documented contract.

## 5. Protect and test the API

Add appropriate rate limits to login, token creation, and expensive search routes. Use HTTPS. Keep tokens in secure client storage, redact them from logs, and document revocation.

Feature tests should cover:

- unauthenticated writes return 401
- an owner can update their book
- another user cannot update or delete it
- invalid fields return validation errors
- public routes never show drafts
- API resources omit private fields
- pagination and search work
- rate limits return the expected response

Use factories, RefreshDatabase, Sanctum test helpers, and fake external services. Test the behavior through HTTP requests rather than only calling controller methods directly.

## 6. Deploy with a secure configuration

Deploy behind HTTPS, point the web server at public, set APP_DEBUG=false, configure production database and cache, run reviewed migrations, supervise queue workers, and monitor logs. Provide a documented API base URL and versioning policy. Make sure CORS matches the intended browser clients and never use CORS as the only access control.

## Practice

1. Which endpoint should require Sanctum authentication?
2. Where should a new book's user ID come from?
3. What API response abstraction should define output fields?
4. Name three authorization tests.
5. Why does CORS not replace API authentication?

### Answers

1. Private create, update, delete, and any other account-specific endpoint.
2. The authenticated user relationship, not a submitted user_id.
3. An API Resource.
4. Owner allowed, other user forbidden, and unauthenticated rejected.
5. Non-browser clients can ignore CORS, and an allowed origin does not prove a caller has permission.

## Challenge: complete and deploy the API

Implement every endpoint in the contract, add API resources and Form Requests, write tests for success and denial, configure Sanctum and rate limits, and create a production checklist.

### Sample answer

Store action outline:

~~~php
public function store(StoreBookRequest $request): BookResource
{
    $book = $request->user()->books()->create($request->validated());

    return new BookResource($book);
}
~~~

Update action outline:

~~~php
public function update(UpdateBookRequest $request, Book $book): BookResource
{
    $this->authorize('update', $book);
    $book->update($request->validated());

    return new BookResource($book);
}
~~~

A test can authenticate a user, attempt to update another user's book, and assert the expected forbidden response. Another test should request the public index and verify that draft titles are absent. Before deployment, confirm HTTPS, secrets, APP_DEBUG=false, migrations, CORS, queue workers, rate limits, monitoring, backups, and API documentation.

## Key takeaways

- Design the API contract and access rules before writing endpoints.
- Derive ownership from the authenticated user.
- Validate input and serialize output through Form Requests and Resources.
- Combine authentication, token abilities, policies, rate limits, and HTTPS.
- Test both successful and denied behavior, then deploy with monitoring and rollback plans.

## Further reading

- [Laravel Sanctum](https://laravel.com/docs/13.x/sanctum)
- [Laravel API resources](https://laravel.com/docs/13.x/eloquent-resources)
- [Laravel testing](https://laravel.com/docs/13.x/testing)
- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
