# Chapter 019: Configuration, Environment Variables, and Secrets

Applications need different settings in local development, testing, and production. Laravel keeps application configuration in config files and loads environment-specific values from the environment. This lets the same code run in several places with different database URLs, mail servers, and debug settings.

## 1. Keep configuration separate from code

Files under config describe application settings. For example, config/app.php contains application-level options, while config/database.php describes supported database connections.

Read settings through the config helper:

~~~php
$timezone = config('app.timezone');
$connection = config('database.default');
~~~

In application code, prefer config() over reading environment variables directly. Laravel's configuration cache is built from configuration files; calling env() in controllers or services can return null after configuration is cached.

## 2. Set environment-specific values

A local .env file can contain values such as:

~~~dotenv
APP_NAME="Reading List"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database/database.sqlite
~~~

The exact database path and variables depend on the database driver and Laravel version. Keep local settings private. Production settings should be supplied by the host, deployment platform, or secret manager.

Laravel normally ignores .env files through Git. Verify that .env is not tracked before committing. Commit the example template, .env.example, with placeholder values only so another developer knows which configuration keys are needed.

Never commit API keys, private tokens, production passwords, signing keys, or real customer data. If a secret is committed, deleting it in a later commit does not erase it from history. Revoke or rotate the exposed secret immediately.

## 3. Add your own application setting

Suppose the application has a support email address. Add it to config/app.php or a focused config file such as config/support.php:

~~~php
return [
    'email' => env('SUPPORT_EMAIL', 'help@example.test'),
];
~~~

Set SUPPORT_EMAIL in the local or production environment file. Read the value in application code with config('support.email'), not env('SUPPORT_EMAIL').

Use environment variables for deployment-specific values, not for every value that could simply live in a config file. This keeps settings discoverable and makes configuration caching predictable.

## 4. Configuration cache and Artisan commands

On a production deployment, Laravel can combine configuration into a cache:

~~~text
php artisan config:cache
~~~

After changing environment settings, rebuild the configuration cache as appropriate for your deployment process. During local development, clear the cache if a change does not seem to take effect:

~~~text
php artisan config:clear
~~~

Do not run configuration caching as a replacement for correct deployment setup. Confirm the production process supplies the right variables and never prints them to logs or build output.

## 5. Debug settings and safe diagnostics

APP_DEBUG should generally be true only for local development. Production errors should not expose stack traces, database details, filesystem paths, or secrets to visitors. Configure logging so operators can investigate errors without returning sensitive information to the browser.

When debugging configuration, inspect only harmless settings. Do not paste the full environment file into a ticket, chat, terminal transcript, or public repository. If you need to verify whether a variable exists, print a boolean or a redacted value rather than the secret itself.

## Practice

1. Explain the difference between env values and config values.
2. Add a SUPPORT_EMAIL variable with a safe fallback.
3. Read the support email from application code.
4. Name two values that must never be committed.
5. Explain what to do if an API key is pushed publicly.

### Answers

1. Environment values are supplied per runtime environment; config files organize settings and are the application-facing source to read.
2. Add SUPPORT_EMAIL=help@example.test to local configuration and define its fallback in config/support.php.
3. Call config('support.email').
4. Examples include production database passwords, API tokens, signing keys, or private credentials.
5. Revoke or rotate the exposed key immediately, review its use, and remove it from active configuration. A later deletion does not remove the secret from Git history.

## Challenge: configure a support contact safely

Add a configurable support email with a placeholder in .env.example, a local value in .env, a config file entry, and a view that displays the configured address. Ensure the real local environment file stays untracked.

### Sample answer

config/support.php:

~~~php
return [
    'email' => env('SUPPORT_EMAIL', 'help@example.test'),
];
~~~

.env.example:

~~~dotenv
SUPPORT_EMAIL=help@example.test
~~~

A developer may set their own value in .env. A Blade view can display:

~~~blade
<a href="mailto:{{ config('support.email') }}">
    Contact support
</a>
~~~

Before pushing, use Git status and verify that .env is not listed as a tracked or staged file. The example file should contain only safe placeholders.

## Key takeaways

- Organize settings in config files and read them through config().
- Use environment variables for values that vary between local, test, and production systems.
- Keep .env private and commit only safe placeholder values in .env.example.
- Do not read env() throughout application code; configuration caching changes how runtime settings are loaded.
- Rotate a secret immediately if it is exposed.

## Further reading

- [Laravel configuration](https://laravel.com/docs/13.x/configuration)
- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
