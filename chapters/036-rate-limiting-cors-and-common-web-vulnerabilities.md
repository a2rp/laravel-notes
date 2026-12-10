# Chapter 036: Rate Limiting, CORS, and Common Web Vulnerabilities

A public application must expect repeated, malformed, and hostile requests. Rate limiting reduces abusive request volume. CORS controls which browser origins may read certain cross-origin responses. Neither replaces authentication, authorization, validation, or secure output handling.

## 1. Apply a rate limit

Laravel provides request throttling middleware. A simple route can use a throttle limit:

~~~php
Route::post('/contact', [ContactController::class, 'store'])
    ->middleware('throttle:5,1');
~~~

This example limits the route to a small number of requests per time window, according to the middleware syntax configured for the installed Laravel version. A named limiter lets you make the policy clearer:

~~~php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('contact-form', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip());
});
~~~

Attach it:

~~~php
Route::post('/contact', [ContactController::class, 'store'])
    ->middleware('throttle:contact-form');
~~~

Choose a key appropriate to the action. A login limiter might combine the normalized account identifier and client address. Avoid a key that lets an attacker trivially bypass a limit by changing one untrusted header.

## 2. Configure CORS intentionally

CORS means Cross-Origin Resource Sharing. Browsers enforce it when a page from one origin tries to read a response from another. Configure only the origins, paths, methods, and headers needed by the application.

Do not use a wildcard origin with credentialed browser requests. CORS is not authentication: a command-line client can ignore browser CORS rules, and an allowed browser origin does not prove the user may access a record.

Laravel applications may include or generate CORS configuration depending on the version and installed packages. Inspect the actual project's configuration and official documentation rather than copying an outdated config file from an unrelated version.

## 3. Common vulnerabilities and their defenses

- SQL injection: use the query builder and bound parameters; allowlist dynamic identifiers.
- Cross-site scripting: render text with Blade's escaped output; sanitize trusted rich HTML.
- Cross-site request forgery: include CSRF tokens in state-changing browser forms.
- Broken access control: authorize every record and action, not just the page link.
- Mass assignment: validate input and protect model attributes.
- Credential attacks: use secure password hashing, rate limits, and recovery flows.
- Unsafe uploads: validate type and size, store outside public paths where appropriate, and serve safely.
- Information leaks: disable detailed debug pages in production and redact secrets from logs.

## 4. Security headers and redirects

Use HTTPS and add appropriate response security headers through the platform or a well-reviewed middleware. Redirect destinations should be validated; never blindly redirect to a URL supplied by an untrusted request parameter.

Keep dependencies updated. Review security advisories and remove packages the project no longer uses.

## 5. Observe and test limits

A 429 response usually indicates the caller exceeded a limit. Provide a clear retry experience without exposing internal implementation details. Tests should verify the expected response after the limit and that legitimate users are not blocked too aggressively.

Rate limits may use a cache store. In a multi-server deployment, configure a shared cache so limits apply consistently across instances.

## Practice

1. Add a small limit to a public contact form.
2. What problem does CORS solve, and what does it not solve?
3. Why should a sort column come from an allowlist?
4. Name three common vulnerabilities and their Laravel defenses.
5. Why does a rate limiter need a shared store in some deployments?

### Answers

1. Add throttle middleware or define a named limiter and attach it to the route.
2. CORS controls browser cross-origin response access; it does not authenticate users or stop non-browser clients.
3. SQL identifiers cannot be treated as normal bound values; arbitrary input could change the query structure.
4. XSS: escaped Blade output; CSRF: CSRF token validation; SQL injection: bound queries; broken access: policies; mass assignment: validated data and model protection.
5. Otherwise requests routed to different servers may each get a separate independent limit counter.

## Challenge: protect a login endpoint

Create a named limiter for login attempts, return a reasonable limit response, and document the other protections the login flow needs.

### Sample answer

~~~php
RateLimiter::for('login', function (Request $request) {
    $email = strtolower((string) $request->input('email'));

    return Limit::perMinute(5)->by($email . '|' . $request->ip());
});
~~~

~~~php
Route::post('/login', [AuthenticatedSessionController::class, 'store'])
    ->middleware('throttle:login');
~~~

Also use framework password hashing, generic failure messages, secure session regeneration, HTTPS-only cookies, CSRF protection for browser forms, and monitoring that never logs passwords or tokens. Verify the exact named limiter syntax against the project's Laravel version.

## Key takeaways

- Rate limits reduce automated abuse and should use an appropriate shared key.
- CORS controls browser cross-origin response access; it is not access control.
- Use escaped output, bound queries, CSRF protection, validation, and server-side authorization.
- Avoid untrusted redirects, unsafe upload handling, and production debug output.
- Test limits and deploy a shared cache where multiple application servers need consistent counters.

## Further reading

- [Laravel rate limiting](https://laravel.com/docs/13.x/rate-limiting)
- [Laravel CSRF protection](https://laravel.com/docs/13.x/csrf)
- [Laravel security](https://laravel.com/docs/13.x/security)
