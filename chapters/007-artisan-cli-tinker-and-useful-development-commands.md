# 007. Artisan CLI, Tinker, and Useful Development Commands

## What Artisan is

Artisan is Laravel's command-line interface. Run it from the root of a Laravel application with php artisan. It can show available commands, inspect routes, generate classes, run migrations, clear caches, and start local development tools.

## Discover commands

~~~sh
php artisan list
php artisan help make:model
php artisan route:list
php artisan about
~~~

Use php artisan help command-name when you need arguments and options. Commands may change between releases, so consult help from the version installed in your project.

## Generate common classes

~~~sh
php artisan make:controller PostController
php artisan make:model Post
php artisan make:migration create_posts_table
php artisan make:request StorePostRequest
php artisan make:test PostTest
~~~

A generator may support additional options, such as creating a model with a migration or controller. Check its help before using less familiar flags. Generated code is a starting point that you should review.

## Tinker

Tinker opens an interactive shell with the Laravel application bootstrapped. It is useful for safely exploring local models and configuration:

~~~sh
php artisan tinker
~~~

Inside Tinker, you can evaluate expressions such as:

~~~php
config('app.name');
now();
App\Models\User::count();
~~~

Be careful: database writes in Tinker are real writes to the configured database. Use a disposable local database for practice.

## A safe command workflow

1. Confirm the terminal is in the project root.
2. Run help for an unfamiliar command.
3. Check the active environment and database before running state-changing commands.
4. Review generated or modified files with Git.
5. Run the relevant tests.

Never run destructive commands against data you care about just to see what they do.

## Exercises

1. Which command lists Artisan commands?
2. How do you learn a command's options?
3. What risk exists when running model updates inside Tinker?
4. Where should you run Artisan from?

### Answers

1. php artisan list.
2. Use php artisan help followed by the command name.
3. Tinker uses the configured app and database; writes can change or delete real records.
4. From the Laravel project root containing the artisan file.

## Challenge

Generate a Post model and PostController, then find both files in the project. Do not create a database migration yet.

### Sample answer

Run php artisan make:model Post and php artisan make:controller PostController. The model normally appears under app/Models and the controller under app/Http/Controllers. Use php artisan list or the docs if your project structure differs.

## Key takeaways

- Artisan exposes framework tasks through readable commands.
- Use help instead of guessing flags.
- Tinker is powerful and acts on the current environment.
- Review generated code and check Git status after generators run.

## Further reading

- [Laravel 13 Artisan console](https://laravel.com/docs/13.x/artisan)
- [Laravel 13 Tinker](https://laravel.com/docs/13.x/tinker)
