# Chapter 030: Authentication Concepts and Laravel Starter Kits

Authentication answers, “Who is making this request?” Authorization answers, “What is this person allowed to do?” A user can be authenticated and still lack permission to edit a particular book. Keep these questions separate throughout an application.

## 1. Authentication building blocks

A typical browser application uses a session to remember a signed-in user across requests. Laravel's authentication guard handles how a request is authenticated, while a user provider retrieves user records. These concepts are configured in config/auth.php.

A protected route can require a signed-in user:

~~~php
Route::get('/account', function () {
    return view('account');
})->middleware('auth');
~~~

The auth middleware checks the current request. It does not decide whether the user owns a particular record; authorization handles that separately.

## 2. Starter kits

A Laravel starter kit gives a project a working foundation for common features such as registration, login, password reset, email verification, and frontend scaffolding. The available kits and commands can change between Laravel releases, so check the official starter-kit page for the version being installed.

Choose a kit based on the UI approach and stack your team wants to maintain. A starter kit creates real application code that should be reviewed and customized. It is not a reason to skip understanding sessions, validation, password security, or authorization.

For a small learning exercise, you can implement a simple sign-in flow yourself while following framework guidance. For a production application, prefer maintained framework scaffolding or a well-reviewed authentication package rather than writing cryptography or session mechanics from scratch.

## 3. Protect routes and keep a public landing page

Use route groups for sections that require authentication:

~~~php
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', DashboardController::class)->name('dashboard');
    Route::resource('books', BookController::class);
});
~~~

If some book pages should be public and others private, do not place every route under the same group. Divide routes according to the actual product rules. A public show page and a private update action may need different access policies.

The UI can hide a link from guests, but server-side middleware or authorization must still protect the endpoint.

## 4. Identity, sessions, and guards

A browser session is usually appropriate for a first-party web application. API clients may instead use tokens or another API-oriented authentication strategy. The correct choice depends on how clients are hosted, how credentials are stored, and whether browser cookies are shared.

Do not put long-lived secrets in browser local storage without a deliberate threat analysis. Use HTTPS in production, secure cookie settings, and short-lived or revocable credentials appropriate to the use case.

## 5. Choose a deliberate sign-in boundary

Before adding auth, decide which pages are public, what user roles exist, how accounts are verified, and what should happen when an account is disabled. Keep authorization decisions close to the data or action they protect, ideally in policies for model-oriented rules.

Use the built-in password hashing and reset flow. Never store raw passwords, write your own hash algorithm, or log authentication secrets.

## Practice

1. Explain the difference between authentication and authorization.
2. Protect a dashboard route with auth middleware.
3. Name two benefits and one limitation of a starter kit.
4. Decide whether a first-party browser page should normally use a session or a personal API token.
5. Explain why hiding an edit button is not enough to secure an update route.

### Answers

1. Authentication identifies the user; authorization checks whether that user may perform an action.
2. Add middleware('auth') to the route or a route group.
3. A starter kit provides common auth flows and scaffolding; its generated code still needs review and customization.
4. A first-party browser flow commonly uses a session; API clients may need tokens depending on their architecture.
5. A visitor can call the endpoint directly, so the server must enforce auth and authorization.

## Challenge: define public and private book routes

Create public routes for the landing page and published book details. Put create, update, and delete routes behind authentication, and note where ownership authorization belongs.

### Sample answer

~~~php
Route::get('/', [HomeController::class, 'index'])->name('home');
Route::get('/books/{book}', [BookController::class, 'show'])
    ->name('books.show');

Route::middleware('auth')->group(function () {
    Route::get('/books/create', [BookController::class, 'create'])
        ->name('books.create');
    Route::post('/books', [BookController::class, 'store'])
        ->name('books.store');
    Route::put('/books/{book}', [BookController::class, 'update'])
        ->name('books.update');
    Route::delete('/books/{book}', [BookController::class, 'destroy'])
        ->name('books.destroy');
});
~~~

The controller or policy should additionally confirm that the signed-in user is allowed to manage the specific book. Route organization is only one layer of the access-control design.

## Key takeaways

- Authentication identifies a user; authorization governs allowed actions.
- Sessions commonly support first-party browser login; API credentials solve different client needs.
- Starter kits save setup time but their generated code still needs review.
- Protect server routes even when the UI hides controls.
- Keep password handling, sessions, and cryptography within well-maintained framework features.

## Further reading

- [Laravel authentication](https://laravel.com/docs/13.x/authentication)
- [Laravel starter kits](https://laravel.com/docs/13.x/starter-kits)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
