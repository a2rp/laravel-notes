# Chapter 045: Build JSON APIs and Enable API Routes

An API lets another application communicate with your Laravel backend using HTTP requests and structured responses such as JSON. API design needs stable routes, input validation, authentication where needed, meaningful status codes, and a deliberate response shape.

## 1. Enable API routes

In a Laravel 13 application, the API installation command can install Sanctum and create API routing support:

~~~text
php artisan install:api
~~~

Confirm the command and its effects in the installed application's Artisan help and official versioned documentation. It may modify dependencies, migrations, and route files. Review those changes before committing.

API routes are commonly defined in routes/api.php and receive an api prefix. For example, a route declared as /books may be reachable under /api/books depending on the framework bootstrap configuration.

## 2. Define resource routes

A simple read endpoint:

~~~php
use App\Http\Controllers\Api\BookController;
use Illuminate\Support\Facades\Route;

Route::get('/books', [BookController::class, 'index'])->name('api.books.index');
Route::get('/books/{book}', [BookController::class, 'show'])->name('api.books.show');
~~~

An API controller can return data as JSON:

~~~php
public function show(Book $book): JsonResponse
{
    return response()->json([
        'data' => [
            'id' => $book->id,
            'title' => $book->title,
            'status' => $book->status,
        ],
    ]);
}
~~~

For a stable public API, use an API Resource rather than manually shaping responses throughout several controllers; the next API chapter covers resources.

## 3. Validate writes and return useful status codes

Validate submitted data before creating a record:

~~~php
public function store(StoreBookRequest $request): JsonResponse
{
    $book = Book::create($request->validated());

    return response()->json([
        'data' => [
            'id' => $book->id,
            'title' => $book->title,
        ],
    ], 201);
}
~~~

A 201 status means a resource was created. A 200 is a successful read or update response, 204 is often used for a successful operation with no response body, 401 means authentication is required or invalid, 403 means the authenticated user lacks permission, 404 means the resource is not found, and 422 commonly represents validation errors.

Use the status code that accurately describes the result. Do not return a 200 response for every condition.

## 4. Keep API and browser behavior distinct

A browser form often uses sessions and redirects after validation failure. An API client usually expects a JSON response and an error status. Laravel selects behavior based on request headers and route middleware; clients should send Accept: application/json when they expect JSON.

Do not build a web page that silently depends on API error conventions or return an HTML redirect to a client expecting JSON. Document the API contract, including fields, statuses, pagination, and authentication.

## 5. Version and protect the contract

Public APIs are contracts that other clients may depend on. Use consistent response shapes, avoid exposing internal model columns, and plan breaking changes. Authenticate private endpoints and authorize each resource. Rate-limit sensitive actions and validate every input even if the caller is another service you own.

Do not put API credentials in frontend JavaScript. Browser code is visible to users.

## Practice

1. Enable API route support in a new Laravel 13 app.
2. Define GET routes for listing and showing books.
3. Validate create input before saving.
4. Which status code should a successful create return?
5. Explain why an API should use a deliberate response shape.

### Answers

1. Run php artisan install:api and review the generated changes.
2. Define routes in the API route file with controller actions and stable route names.
3. Inject a Form Request and use validated() before model creation.
4. 201 Created is commonly appropriate.
5. Returning only intended fields prevents leaking internal data and keeps the contract stable as the model changes.

## Challenge: create a basic books API

Define a public read endpoint for published books and an authenticated create endpoint. Validate create input and return 201 with a response body that exposes only id and title.

### Sample answer

~~~php
Route::get('/books', [BookController::class, 'index'])
    ->name('api.books.index');

Route::middleware('auth:sanctum')->post('/books', [BookController::class, 'store'])
    ->name('api.books.store');
~~~

~~~php
public function store(StoreBookRequest $request): JsonResponse
{
    $book = Book::create($request->validated());

    return response()->json([
        'data' => [
            'id' => $book->id,
            'title' => $book->title,
        ],
    ], 201);
}
~~~

This assumes the API authentication setup is installed and configured. The public index must filter to published records, and create must authorize the authenticated user to create books.

## Key takeaways

- API routes return structured responses for client applications.
- Laravel 13's install:api command can add API routing and Sanctum support.
- Validate writes and return status codes that match the outcome.
- Expose a deliberate response shape rather than serializing an entire model.
- Authenticate private routes, authorize individual actions, and document API behavior.

## Further reading

- [Laravel API routes and installation](https://laravel.com/docs/13.x/routing)
- [Laravel API resources](https://laravel.com/docs/13.x/eloquent-resources)
- [Laravel Sanctum](https://laravel.com/docs/13.x/sanctum)
