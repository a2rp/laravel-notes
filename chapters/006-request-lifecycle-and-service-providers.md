# 006. Request Lifecycle and Service Providers

## The request lifecycle in plain language

A browser sends an HTTP request to the server. Laravel starts the application, prepares its services, matches the request to a route, runs middleware, calls the route or controller, and returns a response.

The exact path through the framework includes more internal steps, but this simplified picture helps you debug:

~~~text
Browser request
    -> web server and public entry point
    -> application bootstrap and service providers
    -> router and route middleware
    -> controller or route closure
    -> response
    -> browser
~~~

For a protected route, authentication middleware may redirect a guest to a login page. For a request with invalid data, validation may return errors before the controller finishes.

## What service providers do

Providers register and bootstrap framework and application services. Registration is for binding services into the container. Booting happens after providers have registered their bindings and is a place to configure integrations that depend on those services.

Your application may list user providers in bootstrap/providers.php. Framework providers also boot many built-in features. Usually you use providers through framework conventions instead of editing framework internals.

## Middleware surrounds route handling

Middleware can inspect an incoming request before it reaches a controller and can inspect or modify a response on the way back. Authentication, CSRF protection, and request throttling are examples of middleware behavior.

A simplified request middleware may reject a missing header, pass an authenticated request onward, and then return the controller response.

## Read the lifecycle through a tiny example

~~~php
use Illuminate\Support\Facades\Route;

Route::get('/lifecycle-demo', function () {
    return response('The router matched this request.', 200);
});
~~~

Run php artisan route:list and find /lifecycle-demo. Visit it in the browser. The server bootstraps the app, loads route definitions, matches GET, executes the closure, and returns status 200.

## Exercises

1. What is the router's job?
2. What is one job middleware can perform?
3. What is a service provider responsible for?
4. Does a controller run before the request is matched to a route?

### Answers

1. Match the HTTP method and request path to registered application behavior.
2. It can authenticate, authorize, throttle, or otherwise inspect a request and response.
3. Registering and bootstrapping application services.
4. No. Routing identifies the route before its controller is dispatched.

## Challenge

Trace a request to /lifecycle-demo. Write one sentence for each stage from browser request through response.

### Sample answer

The browser sends GET /lifecycle-demo. Laravel boots its services, the router matches the GET route, middleware runs, the closure returns a response with status 200, and Laravel sends that response to the browser.

## Key takeaways

- The lifecycle gives you a useful debugging map.
- Providers configure services; middleware surrounds request handling.
- Route matching precedes controller execution.
- Use logs and the route list to observe what your application is doing.

## Further reading

- [Laravel 13 request lifecycle](https://laravel.com/docs/13.x/lifecycle)
- [Laravel 13 service providers](https://laravel.com/docs/13.x/providers)
- [Laravel 13 middleware](https://laravel.com/docs/13.x/middleware)
