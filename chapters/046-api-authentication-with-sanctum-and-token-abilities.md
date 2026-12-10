# Chapter 046: API Authentication with Sanctum and Token Abilities

Laravel Sanctum supports two common first-party patterns: cookie-based authentication for a first-party SPA and personal access tokens for API clients. Choose the pattern that fits the client. A browser SPA on the same trusted application domain often benefits from session cookies; external integrations may need revocable tokens.

## 1. Enable Sanctum for token use

Install API support as described in the previous chapter, then configure the User model to use HasApiTokens:

~~~php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens;
}
~~~

Sanctum also requires its token storage migration. Check the generated install changes and run the migrations for the environment.

## 2. Create and use a personal access token

Create a token after the user has authenticated and is authorized to request one:

~~~php
$token = $user->createToken(
    'mobile-client',
    ['books:read', 'books:write'],
)->plainTextToken;
~~~

Return the plain text token only at creation time over HTTPS. Store it securely on the client. The database stores a hash, so the full token cannot be recovered later. Do not log or commit the token.

An API client sends it in an Authorization bearer header. Protect routes with Sanctum:

~~~php
Route::middleware('auth:sanctum')->get('/me', function (Request $request) {
    return $request->user();
});
~~~

Return a deliberate API resource rather than serializing the full user model.

## 3. Check token abilities

A route can require an ability:

~~~php
Route::middleware(['auth:sanctum', 'abilities:books:read'])
    ->get('/books', [BookController::class, 'index']);
~~~

A token ability limits that token's intended scope. It does not replace policies. The application must still check whether the authenticated user may view the particular book.

For first-party SPA requests, Sanctum's stateful session authentication behaves differently from a personal access token. Sanctum may report token ability checks permissively for first-party authenticated sessions; do not use token abilities as a substitute for user authorization.

## 4. Revoke tokens

Revoke the current token:

~~~php
$request->user()->currentAccessToken()->delete();
~~~

Revoke all personal access tokens only when the product intentionally requires that action:

~~~php
$user->tokens()->delete();
~~~

Provide a token management interface so users can see and revoke their own devices. Never let a user delete another user's tokens.

## 5. First-party SPA cookie authentication

For a first-party SPA, Sanctum can use Laravel's session cookie instead of a token in local storage. Configure stateful domains, CORS, cookies, and CSRF according to the official Sanctum documentation. The SPA first obtains the CSRF cookie from the configured endpoint, then sends credentials and the session cookie on subsequent requests.

Use HTTPS and keep frontend and backend origins within the supported configuration. Do not disable CSRF protection for a cookie-authenticated SPA, because browsers send cookies automatically.

## Practice

1. Create a token with books:read ability.
2. Protect an API route with auth:sanctum.
3. Explain why the token should be shown only once.
4. Revoke the current token.
5. Why does a token ability not replace a policy?

### Answers

1. Call createToken with the token name and ability list.
2. Attach auth:sanctum middleware to the route.
3. Sanctum stores a hash; the original plain token cannot be retrieved later.
4. Delete currentAccessToken() for the current token.
5. Abilities describe token scope; policies decide whether the user can access a specific resource.

## Challenge: support a read-only integration token

Create a token with read-only book access, protect a listing route, return only published books, and provide a logout/revocation endpoint for the current token.

### Sample answer

~~~php
$plainTextToken = $user->createToken('catalog-reader', ['books:read'])
    ->plainTextToken;
~~~

~~~php
Route::middleware(['auth:sanctum', 'abilities:books:read'])
    ->get('/books', [BookController::class, 'publishedIndex']);

Route::middleware('auth:sanctum')->delete('/tokens/current', function (Request $request) {
    $request->user()->currentAccessToken()?->delete();

    return response()->noContent();
});
~~~

The controller must filter to published records and return a resource collection. Add tests for unauthenticated access, a token lacking the ability, a token with the ability, and policy-based access to individual records.

## Key takeaways

- Sanctum supports first-party SPA sessions and personal access tokens for different clients.
- Personal tokens are shown once, stored hashed, scoped with abilities, and revocable.
- auth:sanctum authenticates a request; policies still authorize specific records.
- Cookie-based SPA authentication requires correct stateful, CORS, HTTPS, and CSRF configuration.
- Never store bearer tokens in logs, source code, or an unsafe client location.

## Further reading

- [Laravel Sanctum](https://laravel.com/docs/13.x/sanctum)
- [Laravel authorization](https://laravel.com/docs/13.x/authorization)
- [Laravel CSRF protection](https://laravel.com/docs/13.x/csrf)
