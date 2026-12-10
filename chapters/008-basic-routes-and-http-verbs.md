# 008. Basic Routes and HTTP Verbs

## What a route does

A route matches an HTTP method and a URI path, then runs a closure or controller action. In Laravel, browser-facing routes are commonly placed in routes/web.php. That route file receives the web middleware group, which includes browser-oriented features such as sessions and CSRF protection.

## Basic routes

~~~php
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('welcome');
});

Route::get('/about', function () {
    return 'About this site';
});
~~~

A route can return a string, a view, JSON, a redirect, or a response object. Keep simple examples in route closures; move growing application logic to a controller.

## HTTP methods express intent

- GET retrieves or displays information and should not perform a destructive change.
- POST submits data or requests creation of a resource.
- PUT often replaces a resource representation.
- PATCH updates part of a resource.
- DELETE requests removal of a resource.

A browser form supports GET and POST directly. Laravel's method spoofing lets forms submit PUT, PATCH, or DELETE safely; see the forms chapter.

## Test and inspect a route

Run:

~~~sh
php artisan route:list
~~~

This lists registered routes and helps reveal the HTTP method, URI, route name, action, and middleware. Visit the route using the matching method. Typing a URL in the address bar sends GET; it does not test a POST route.

## Example: a contact page

~~~php
Route::get('/contact', function () {
    return view('contact');
});
~~~

The view contact maps to resources/views/contact.blade.php. Laravel finds the template using dot notation when a view is returned.

## Exercises

1. Which method does a normal address-bar visit use?
2. Should a GET route delete a database record?
3. Where do standard browser web routes live?
4. Which Artisan command lists routes?
5. What may a route return?

### Answers

1. GET.
2. No. GET should retrieve information and should not cause destructive changes.
3. routes/web.php.
4. php artisan route:list.
5. Text, a view, JSON, a redirect, or another HTTP response.

## Challenge

Create a GET route at /help that returns a Blade view named help. Then find it in the route list.

### Sample answer

~~~php
Route::get('/help', function () {
    return view('help');
});
~~~

Create resources/views/help.blade.php and run php artisan route:list to confirm the route.

## Key takeaways

- A route matches both method and path.
- Use GET for retrieval and non-destructive display.
- Route files are convenient for small mappings, not large business logic.
- Use route:list to debug registration and middleware.

## Further reading

- [Laravel 13 routing](https://laravel.com/docs/13.x/routing)
- [HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)
