# 004. Run the App, Environment, and First Troubleshooting Steps

## Start and stop the local server

From the application root, run:

~~~sh
php artisan serve
~~~

Artisan prints a local address. Keep the terminal process running while you test in the browser. Press Ctrl+C in that terminal to stop the server.

If the default port is busy, read the options with php artisan serve --help. Do not expose the development server as a substitute for production hosting.

## Environment settings

Laravel reads machine-specific settings from environment configuration. A local .env file may contain the app environment, database connection, mail driver, and secrets. Use .env.example as a guide, but never commit real credentials or production values.

A setting can look like this:

~~~text
APP_NAME="Recipe Box"
APP_ENV=local
APP_DEBUG=true
~~~

Production settings belong in the hosting platform's protected environment or an approved secret store. Do not paste secrets into issues, screenshots, or public README files.

Application code should read configuration through config files and the config helper. The env helper belongs in configuration files; configuration caching changes how environment values are loaded.

## The application key

A fresh setup normally generates an application key. If your local environment says the key is missing, follow the installation guide and run:

~~~sh
php artisan key:generate
~~~

The application key is used by Laravel's encryption services. It is not a user's password and not automatically a JWT signing key.

## Database setup

A new application may use SQLite. Check the local database settings, then create the schema with:

~~~sh
php artisan migrate
~~~

Never connect a beginner exercise to a production database. Chapter 020 compares database choices, and Chapter 021 explains migrations.

## Troubleshoot methodically

1. Is the local server still running?
2. Is the browser using the right host, port, and path?
3. Does the route exist? Run php artisan route:list.
4. Is the terminal in the folder containing artisan?
5. Does the error name a missing extension, database, permission, or environment setting?
6. Check Laravel's configured log without sharing secret values.
7. If configuration was cached, use the documented local cache-clearing command.

Change one thing at a time and repeat the request so you know which change mattered.

## Exercises

1. What does Ctrl+C do in the server terminal?
2. Should .env be committed?
3. What does php artisan key:generate create or update?
4. Which command lists registered routes?
5. Why should a practice app not use the production database?

### Answers

1. It stops the running server process.
2. No. It may contain private credentials and machine-specific configuration.
3. It generates the Laravel application encryption key.
4. php artisan route:list.
5. Experiments could expose or destroy real data.

## Challenge

Start the local server, list routes, visit one page, then stop the server. Record what happens at each step.

### Sample answer

Run php artisan serve and keep it open. In another terminal run php artisan route:list. Open a route shown in the list. After Ctrl+C, the browser can no longer reach that local server process.

## Key takeaways

- Keep local configuration and secrets out of Git.
- Laravel's app key has a specific encryption purpose.
- Check server, route, path, environment, and logs in a fixed order.
- Never use production data for beginner experiments.

## Further reading

- [Laravel 13 configuration](https://laravel.com/docs/13.x/configuration)
- [Laravel 13 deployment](https://laravel.com/docs/13.x/deployment)
- [Laravel 13 Artisan console](https://laravel.com/docs/13.x/artisan)
