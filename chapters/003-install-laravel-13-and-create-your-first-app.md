# 003. Install Laravel 13 and Create Your First App

## Before installing

Laravel 13 needs a compatible PHP installation, Composer, and the required PHP extensions. Check the official installation requirements first. If your computer has more than one PHP version, check which one Composer is using.

## Create an application with Composer

From a terminal, move to a workspace folder and run:

~~~sh
composer create-project laravel/laravel:^13.0 recipe-box
cd recipe-box
~~~

This creates a project directory named recipe-box, downloads Laravel and its dependencies, and prepares the starter files. Wait for Composer to finish successfully before trying Artisan commands.

Laravel's installer is another supported way to create an application. It may offer prompts for starter kits and database options. Select only options you understand; you can add features later.

## Start the app

From inside recipe-box:

~~~sh
php artisan serve
~~~

Open the local URL printed by Artisan. The local server is for development, not a production website exposed to the internet. Stop it with Ctrl+C in the terminal running it.

## Add a first route

Open routes/web.php and add:

~~~php
use Illuminate\Support\Facades\Route;

Route::get('/hello', function () {
    return 'Hello, Laravel!';
});
~~~

Visit the same local address with /hello appended. The browser sends a GET request, so the GET route matches and returns the text.

## What Composer created

The project contains Laravel's application skeleton, configuration, route files, tests, and dependency declarations. composer.json declares dependencies; composer.lock records exact resolved versions. The vendor directory contains downloaded packages. Do not edit vendor files directly.

## Troubleshooting checklist

- Check php -v and composer --version.
- Confirm the terminal is in the project directory containing artisan.
- Read Composer's full error; it may identify a missing PHP extension.
- Confirm php artisan serve is still running.
- Use php artisan route:list to confirm the route exists.
- Check the URL path and HTTP method.
- Do not fix permission problems by making the entire system writable.

## Exercises

1. What project folder does the example create?
2. Which command starts the local Laravel development server?
3. Which route method matches a browser visit to /hello?
4. Is the local server intended for production?
5. Where does Composer store exact resolved dependency versions?

### Answers

1. recipe-box.
2. php artisan serve.
3. GET.
4. No. Follow Laravel's deployment guidance for production.
5. composer.lock.

## Challenge

Create an app named notes-app. Add a GET route at /status that returns a message, then verify it in your browser.

### Sample answer

~~~php
Route::get('/status', function () {
    return 'Notes app is running.';
});
~~~

Run php artisan serve from notes-app, then visit the local address followed by /status.

## Key takeaways

- Verify PHP and Composer requirements before installing.
- Run Artisan from the application root.
- The browser path and request method must match a route.
- Use the development server only for local development.

## Further reading

- [Laravel 13 installation](https://laravel.com/docs/13.x/installation)
- [Laravel 13 routing](https://laravel.com/docs/13.x/routing)
