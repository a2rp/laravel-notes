# 001. What Is Laravel and How a Request Becomes a Page

## What Laravel is

Laravel is a PHP web application framework. A framework gives your application a reliable structure and ready-made tools for common work such as routing, database access, validation, sessions, authentication, testing, and sending email.

Without a framework, you might write your own code to inspect every URL, parse form data, connect to the database, and build a response. Laravel provides conventions and components for those jobs so you can focus on what your application should do.

Laravel is not a programming language or a database. You write Laravel applications in PHP, and your app can connect to a supported database such as SQLite, MySQL, or PostgreSQL.

## First mental model: request in, response out

When someone visits a page, the browser sends an HTTP request. Laravel receives it, finds the matching route, runs any middleware, executes a route or controller, and sends an HTTP response back.

Example: a browser requests GET /about. A route can return a Blade view:

~~~php
use IlluminateSupportFacadesRoute;

Route::get('/about', function () {
    return view('about');
});
~~~

The response might contain HTML. For an API route, the response might contain JSON. A request can also submit a form or ask the server to create, update, or delete data.

A simplified flow is:

1. The web server directs the request to Laravel's public entry point.
2. Laravel boots the application and its service providers.
3. The router matches the HTTP method and URL.
4. Middleware may check or modify the request.
5. A route or controller performs the application work.
6. Laravel creates a response and returns it to the browser or API client.

The real lifecycle has more steps. The [official request lifecycle guide](https://laravel.com/docs/13.x/lifecycle) explains the full process.

## What the common parts do

| Part | Beginner explanation | Example |
| --- | --- | --- |
| Route | Connects an HTTP method and URL to behavior | GET /about |
| Controller | Organizes request-handling methods | AboutController |
| View | A template used to render a page | resources/views/about.blade.php |
| Model | Represents and works with a kind of stored data | AppModelsPost |
| Migration | Describes a database structure change | create_posts_table |
| Middleware | Runs around a request, often for checks | require a signed-in user |

These pieces can be introduced gradually. A tiny page may use a route closure; a larger feature is easier to maintain when its responsibilities are organized.

## A small complete example

Add a route to routes/web.php:

~~~php
use IlluminateSupportFacadesRoute;

Route::get('/hello', function () {
    return 'Hello from Laravel!';
});
~~~

Start the local development server from the project directory:

~~~sh
php artisan serve
~~~

Visit the local address printed by Artisan and open /hello. Laravel matches the GET request to the route and sends the returned text as the response.

Now return a view instead. Create resources/views/greeting.blade.php:

~~~html
<h1>Hello, {{ $name }}</h1>
<p>Welcome to your first Laravel view.</p>
~~~

Then update the route:

~~~php
Route::get('/hello', function () {
    return view('greeting', ['name' => 'Asha']);
});
~~~

The double braces in Blade display escaped output. Escaping is important because it helps prevent user-controlled text from being interpreted as HTML or script.

## Framework conventions help

Laravel expects files to live in familiar locations. Routes usually live in routes, views in resources/views, and application classes under app. Following conventions makes projects easier for teammates to understand and helps Laravel discover your code.

You do not need to memorize every folder now. Chapter 005 introduces the project structure in more detail.

## Beginner vocabulary

- **HTTP:** the request and response protocol used by browsers and web servers.
- **Route:** a rule that matches a request to application behavior.
- **Server:** software that receives a request and sends a response.
- **Database:** a system that stores and retrieves structured application data.
- **Template:** a file that combines page structure with dynamic values.
- **Framework:** reusable software that provides structure and common application tools.

## Exercises

1. Is Laravel a programming language, a framework, or a database?
2. What does a route do?
3. What kind of response can a page route return?
4. In the hello example, what URL path is matched?
5. Why does Blade use escaped output for values?

### Answers

1. Laravel is a PHP web application framework.
2. A route matches an HTTP method and URL to behavior in the application.
3. It can return HTML, text, JSON, a redirect, or another HTTP response.
4. The path is /hello, and the example matches the GET method.
5. Escaping prevents text from being treated as markup or executable script, helping protect the page from cross-site scripting.

## Challenge

Create a route for /welcome that returns a page containing your name and one sentence about what you want to build. Use a Blade view rather than returning a long HTML string from the route.

### Sample answer

Create resources/views/welcome.blade.php:

~~~html
<h1>Welcome, {{ $name }}</h1>
<p>I am learning Laravel to build useful web applications.</p>
~~~

Then add this to routes/web.php:

~~~php
Route::get('/welcome', function () {
    return view('welcome', ['name' => 'Asha']);
});
~~~

Run the local server and visit /welcome. Change the name and sentence to make the page your own.

## Key takeaways

- Laravel is a PHP framework, not a language or database.
- A web request is matched to application behavior and returned as a response.
- Routes, controllers, views, models, migrations, and middleware have different jobs.
- Laravel conventions organize code; examples should be tested in a local practice app.
- Validate input and escape output instead of trusting browser-submitted data.

## Further reading

- [Laravel 13 documentation](https://laravel.com/docs/13.x)
- [Request lifecycle](https://laravel.com/docs/13.x/lifecycle)
- [Routing](https://laravel.com/docs/13.x/routing)
- [Blade templates](https://laravel.com/docs/13.x/blade)
