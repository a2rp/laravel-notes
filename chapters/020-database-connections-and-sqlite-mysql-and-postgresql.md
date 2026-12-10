# Chapter 020: Database Connections and SQLite, MySQL, PostgreSQL

A database stores information after a request ends. Laravel supports several database systems through a consistent connection configuration and query APIs. You can use SQLite for a quick local learning project, or use MySQL or PostgreSQL when the project needs a separate database server or a production-like setup.

## 1. How Laravel chooses a connection

The default connection is configured in config/database.php. That file reads environment values such as DB_CONNECTION and database credentials. Application code can use Eloquent or the query builder without manually opening a socket to the database.

Check the configured default connection:

~~~php
$connectionName = config('database.default');
~~~

Choose a connection intentionally for each environment. Local, test, staging, and production may use different databases, but migrations and application code should behave consistently.

## 2. SQLite for a small local app

SQLite stores a database in a file instead of requiring a database server. Create an empty file if your Laravel installation expects it, then set a suitable path in .env:

~~~dotenv
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/project/database/database.sqlite
~~~

Use an absolute path supported by your operating system. Some Laravel application setups provide SQLite defaults. Check the generated .env.example and config/database.php for the setup in your installed version.

Run migrations after confirming the connection:

~~~text
php artisan migrate
~~~

SQLite is convenient for tutorials and automated tests. Its behavior and concurrency characteristics differ from a networked database, so verify important production behavior with the production database engine.

## 3. MySQL or MariaDB

A typical local MySQL configuration includes:

~~~dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=reading_list
DB_USERNAME=app_user
DB_PASSWORD=replace-with-a-local-secret
~~~

Create the database and account using your database server's tools. Grant the application account only the permissions it needs. Do not use the database administrator account for a public application.

If the server is inside a container, DB_HOST is often a service name on the container network rather than 127.0.0.1. The exact host depends on how the services are deployed.

## 4. PostgreSQL

A PostgreSQL connection typically uses:

~~~dotenv
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=reading_list
DB_USERNAME=app_user
DB_PASSWORD=replace-with-a-local-secret
~~~

Install the PHP database extension required by your chosen database driver. If a connection fails, check that the server is running, the port is reachable, credentials are correct, the database exists, and the PHP extension is enabled.

## 5. Test connectivity safely

Use a command such as php artisan migrate:status to ask Laravel to connect and show migration state. If the connection fails, read the first useful error and verify one setting at a time. Avoid printing passwords while debugging.

Before changing databases, back up important data and confirm which environment you are connected to. A command run against production can make real schema changes. Use separate credentials and carefully controlled deployment access.

## Practice

1. What does DB_CONNECTION control?
2. Name two differences between SQLite and a server database.
3. Write example environment settings for a local MySQL database.
4. What should you check when Laravel cannot connect?
5. Why should the app not use a database administrator account?

### Answers

1. It selects the database connection configuration Laravel should use by default.
2. SQLite stores data in a file and has different locking/concurrency behavior; a server database accepts network connections and has its own service and account setup.
3. Set DB_CONNECTION=mysql, DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, and DB_PASSWORD to values for the local server.
4. Check the selected driver and PHP extension, server status, host, port, database name, username, password, and network access.
5. An application account should have limited privileges. If it is compromised, the impact is smaller than if an administrator account is exposed.

## Challenge: switch environments without changing application code

Configure local development to use SQLite and a test or staging environment to use PostgreSQL. Run migrations in each environment and document how to verify which connection is active without revealing credentials.

### Sample answer

Local .env:

~~~dotenv
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/project/database/database.sqlite
~~~

Staging environment settings:

~~~dotenv
DB_CONNECTION=pgsql
DB_HOST=database.internal
DB_PORT=5432
DB_DATABASE=reading_list
DB_USERNAME=reading_list_app
DB_PASSWORD=provided-by-the-deployment-secret-store
~~~

Verify the selected connection with config('database.default') in a safe local-only diagnostic or by inspecting the environment's resolved configuration. Remove temporary diagnostics before deployment. Run migrations only after confirming the target environment and backup plan.

## Key takeaways

- Laravel selects database settings from config/database.php and environment values.
- SQLite is easy to start with; MySQL and PostgreSQL run as database servers.
- Install the required PHP driver and verify network, credentials, and database existence.
- Use a least-privileged application account and keep credentials secret.
- Confirm the target environment before running schema-changing commands.

## Further reading

- [Laravel database configuration](https://laravel.com/docs/13.x/database)
- [Laravel migrations](https://laravel.com/docs/13.x/migrations)
