# 012. Middleware and the HTTP Request Pipeline

## What middleware does

Middleware sits around a request. It can inspect the request before the controller runs and inspect the response before it returns. Authentication, request throttling, and CSRF protection are common examples.

A route can use existing middleware:

~~~php
Route::get('/account', [AccountController::class, 'show'])->middleware('auth');
~~~

The auth middleware redirects a browser guest to sign in or otherwise applies the configured authentication behavior.

## Create custom middleware

Generate a middleware class:

~~~sh
php artisan make:middleware EnsureAccountIsActive
~~~

A simplified middleware implementation:

~~~php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureAccountIsActive
{
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->user() && ! $request->user()->is_active) {
            abort(403);
        }

        return $next($request);
    }
}
~~~

The call to next passes the request down the pipeline. If the middleware returns a response or aborts, later route code does not run.

## Register and apply middleware

Laravel 13 middleware configuration is commonly in bootstrap/app.php. Follow the version-specific middleware documentation when adding an alias. Then attach the alias to a route or group:

~~~php
Route::middleware(['auth', 'active-account'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
});
~~~

Use built-in middleware when it already provides the behavior you need. Avoid writing a second authentication system around the framework's own features.

## Request and response direction

Incoming request middleware usually runs in the order registered. The response travels back through the middleware stack in reverse. This makes middleware useful for timing, headers, request checks, and consistent response transformations.

## Exercises

1. What happens when middleware returns early?
2. Which middleware commonly protects a signed-in page?
3. Where is middleware configured in a standard Laravel 13 app?
4. Why should you use a built-in middleware when it fits?

### Answers

1. The remaining pipeline and controller action are skipped.
2. The auth middleware.
3. Commonly in bootstrap/app.php; check the version-specific documentation.
4. It avoids duplicating framework behavior and reduces mistakes.

## Challenge

Create a middleware that blocks inactive accounts, register it as active-account, and apply it with auth to a dashboard route.

### Sample answer

Generate EnsureAccountIsActive. In handle, check the authenticated user's active flag and return a 403 for inactive users; otherwise return next($request). Register the alias in bootstrap/app.php and apply both auth and active-account to the dashboard route.

## Key takeaways

- Middleware can inspect or stop requests and can modify responses.
- Returning next($request) continues to the next stage.
- Register aliases in the framework-supported configuration for your version.
- Authentication and authorization middleware solve different questions.

## Further reading

- [Laravel 13 middleware](https://laravel.com/docs/13.x/middleware)
- [Laravel 13 authentication](https://laravel.com/docs/13.x/authentication)
