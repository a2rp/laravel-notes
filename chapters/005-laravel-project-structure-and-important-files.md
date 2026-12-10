# 005. Laravel Project Structure and Important Files

## A quick map

Laravel uses conventional directories so developers can find application code and framework resources.

| Path | Purpose |
| --- | --- |
| app/ | Application classes and business logic |
| app/Http/Controllers/ | Controllers that handle web and API requests |
| app/Models/ | Eloquent model classes |
| bootstrap/ | Application bootstrap and startup configuration |
| config/ | Framework and application configuration |
| database/migrations/ | Versioned descriptions of schema changes |
| database/seeders/ | Classes that insert initial or sample data |
| public/ | Public web root and public assets |
| resources/views/ | Blade templates |
| resources/css and resources/js | Frontend source assets |
| routes/web.php | Browser-facing web routes |
| routes/console.php | Console commands and scheduling setup |
| storage/ | Logs, cache, and generated application files |
| tests/ | Automated tests |
| vendor/ | Composer-installed packages; do not edit or commit it |

A new application may contain additional files depending on the Laravel version and installed starter kit.

## Follow one request

For a browser page, routes/web.php can match a path and call a controller. A controller can validate input and coordinate work with an Eloquent model. It can then return a Blade view from resources/views. Laravel renders the view and sends an HTTP response.

A route file should not become a giant collection of database operations and HTML strings. Separate responsibilities as a feature grows.

## Root files to recognize

- artisan is the command-line entry point for Laravel.
- composer.json lists project dependencies and scripts.
- composer.lock records resolved dependency versions.
- phpunit.xml configures test execution.
- vite.config.js configures frontend assets in a Vite-based project.
- .gitignore tells Git which generated and local files to exclude.
- .env.example documents setting names without real credentials.

## Use Artisan to discover and generate

~~~sh
php artisan list
php artisan route:list
php artisan make:controller PostController
php artisan make:model Post
~~~

After generating a class, open the file and inspect it. Generator options can create related files, and exact defaults may change between versions.

## Example organization

Suppose a page lists recipes:

- routes/web.php maps GET /recipes to RecipeController@index.
- app/Http/Controllers/RecipeController.php loads recipe records.
- app/Models/Recipe.php represents recipe data.
- resources/views/recipes/index.blade.php displays the list.

This is a naming example, not a requirement to create all files immediately.

## Exercises

1. Where do browser-facing web routes usually live?
2. Where should a Blade template go?
3. Why should you not edit files under vendor/?
4. Which file declares Composer dependencies?
5. Where does Laravel commonly write application logs?

### Answers

1. routes/web.php.
2. Under resources/views.
3. Composer can overwrite them; customize supported application code or package configuration instead.
4. composer.json; composer.lock records exact resolved versions.
5. Under storage/logs, depending on the logging configuration.

## Challenge

Design a file map for a small blog page. Name its route, controller, model, and view paths.

### Sample answer

Route: GET /posts in routes/web.php. Controller: app/Http/Controllers/PostController.php. Model: app/Models/Post.php. View: resources/views/posts/index.blade.php.

## Key takeaways

- Learn the main paths before trying to memorize the full tree.
- Use Artisan to inspect routes and generate common classes.
- Do not edit installed dependencies or commit local secrets.
- Organize larger features into route, controller, model, and view responsibilities.

## Further reading

- [Laravel 13 directory structure](https://laravel.com/docs/13.x/structure)
- [Laravel 13 request lifecycle](https://laravel.com/docs/13.x/lifecycle)
- [Composer basic usage](https://getcomposer.org/doc/01-basic-usage.md)
