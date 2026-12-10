# Chapter 057: Build a Reusable Laravel Package

A package extracts functionality so other Laravel applications can install and reuse it. A package may provide a service, command, configuration file, routes, views, migrations, or a combination. Start with one clear purpose and avoid depending on application-specific models.

## 1. Plan the package boundary

Before writing code, answer:

- What problem does the package solve?
- Which Laravel and PHP versions does it support?
- What public API will another application use?
- Which dependencies are required?
- How will consumers configure and test it?

A package that assumes a particular app's User or Book model is tightly coupled. Prefer contracts, configuration, callbacks, and documented extension points where appropriate.

## 2. Add package metadata

A Composer package needs a composer.json with its name, supported PHP/Laravel versions, autoload rules, and development dependencies. A common PSR-4 mapping points a vendor namespace to src:

~~~json
{
  "name": "example/reading-tools",
  "description": "Reusable helpers for reading applications",
  "type": "library",
  "autoload": {
    "psr-4": {
      "Example\\\\ReadingTools\\\\": "src/"
    }
  }
}
~~~

Follow Composer's package naming and autoload rules. Run composer dump-autoload while developing a local package.

## 3. Register a service provider

A package service provider is the integration point with Laravel:

~~~php
namespace Example\ReadingTools;

use Illuminate\Support\ServiceProvider;

class ReadingToolsServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->mergeConfigFrom(__DIR__ . '/../config/reading-tools.php', 'reading-tools');
    }

    public function boot(): void
    {
        $this->publishes([
            __DIR__ . '/../config/reading-tools.php' => config_path('reading-tools.php'),
        ], 'reading-tools-config');
    }
}
~~~

Composer package discovery can register the provider automatically when configured in package metadata. Check Laravel's package discovery conventions for the version supported by the package.

Configuration should have safe defaults. Do not publish a package configuration containing real API keys.

## 4. Add migrations, commands, views, and routes only when needed

A package can load its own migrations, routes, or views through the provider. Publish assets or configuration with a clear tag. Avoid automatically modifying a consuming application's files without an explicit command or documented step.

Keep routes namespaced and avoid collisions. Prefix configuration keys and command names with the package identity.

## 5. Test and document the package

Use a package-testing setup compatible with the target Laravel versions. Test service behavior, provider registration, configuration, migrations, and commands. Include installation steps, supported versions, example code, upgrade notes, and known limitations in the README.

Run static analysis and tests against the Laravel versions you claim to support. A package's public API should change carefully because consumers may depend on it.

## Practice

1. Define the purpose and supported versions of a small package.
2. Add a Composer PSR-4 mapping.
3. Create a service provider that merges a default configuration file.
4. Why should package commands and route names be prefixed?
5. Name three areas package tests should verify.

### Answers

1. Write a one-sentence problem statement and list PHP/Laravel support.
2. Map a vendor namespace to the package src directory in composer.json.
3. Implement register() and mergeConfigFrom().
4. Prefixes reduce name collisions with the consuming application and other packages.
5. Service behavior, provider registration, configuration, migrations, commands, or supported framework versions.

## Challenge: create a configurable greeting package

Build a package that exposes a GreetingService and configurable default greeting. Register the service through a provider and write a test that changes the configured message.

### Sample answer

Configuration file:

~~~php
return [
    'message' => 'Hello',
];
~~~

Service:

~~~php
class GreetingService
{
    public function greeting(string $name): string
    {
        return config('reading-tools.message') . ', ' . $name . '!';
    }
}
~~~

Provider registration:

~~~php
$this->mergeConfigFrom(__DIR__ . '/../config/reading-tools.php', 'reading-tools');

$this->app->singleton(GreetingService::class);
~~~

In a test, set the reading-tools.message configuration to Welcome and assert that greeting('Sam') returns Welcome, Sam!. Also test package discovery and the documented installation path in a sample Laravel app.

## Key takeaways

- A package should solve one clear, reusable problem.
- Composer metadata and PSR-4 mappings define how classes are loaded.
- Service providers integrate services and optional Laravel resources.
- Prefix config keys, commands, and routes to prevent collisions.
- Document version support and test installation in supported applications.

## Further reading

- [Laravel package development](https://laravel.com/docs/13.x/packages)
- [Composer autoloading](https://getcomposer.org/doc/01-basic-usage.md#autoloading)
