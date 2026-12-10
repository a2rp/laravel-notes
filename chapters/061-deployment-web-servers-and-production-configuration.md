# Chapter 061: Deployment, Web Servers, and Production Configuration

Deployment moves an application into an environment where real users can access it. A production release needs compatible PHP and extensions, secure environment values, a database, writable storage, built frontend assets, a web server pointed at the correct directory, and a repeatable release process.

## 1. Check framework requirements

Laravel 13 requires PHP 8.3 or later according to the versioned installation documentation. Confirm the required PHP extensions and database driver for the exact Laravel release and packages in the application.

The server and local development environment should use compatible PHP versions. Run the project's Composer platform checks and tests before deployment.

## 2. Configure the web server safely

The web server document root must point to Laravel's public directory, not the repository root. The public directory contains the front controller. Exposing the project root could reveal environment files, source code, or dependencies.

Configure HTTPS, correct hostnames, and trusted proxy behavior. Ensure only required files are publicly accessible. Use the hosting platform's recommended PHP-FPM or application server configuration.

## 3. Supply production environment values

Provide production environment settings through a secure deployment platform or secret manager. Keep APP_DEBUG=false. Configure the production database, mail, cache, queue, session, and filesystem services. Never commit production .env values or print secrets in build logs.

Set APP_URL and trusted host or proxy settings appropriately. Confirm the correct app key is managed securely before deploying data encrypted with it.

## 4. Build and release the application

A deployment pipeline commonly performs steps such as:

~~~text
composer install --no-dev --prefer-dist --optimize-autoloader
npm ci
npm run build
php artisan optimize
php artisan migrate --force
~~~

The order varies by release process. Do not run database migrations until the target environment is confirmed and a backup/recovery plan exists. Review migrations for compatibility with the currently running application, especially when deploying with no downtime.

Laravel's optimize command caches framework metadata. Use the commands appropriate for the installed version and clear or rebuild caches after configuration changes.

## 5. Set filesystem and worker services

Give the application process write access only to required locations such as storage and bootstrap/cache. Avoid granting broad write permissions to the entire source tree.

Run queue workers under a process manager and restart them during deployment. Configure the scheduler using a cron or platform service. Ensure queue, cache, session, and storage drivers are suitable for multiple application instances.

## 6. Monitor the running application

Set up health checks, structured logs, error monitoring, queue monitoring, database backups, and uptime alerts. Test the release with a smoke test and a rollback plan. Verify static assets, authentication, database-backed pages, background jobs, and file uploads after deployment.

## Practice

1. Which directory should the web server expose?
2. What should APP_DEBUG be in production?
3. Name four services that need production configuration.
4. Why should a migration be reviewed before deployment?
5. What process runs queued jobs after release?

### Answers

1. Laravel's public directory.
2. false.
3. Database, mail, cache, queue, session, filesystem, and broadcasting are examples.
4. It may lock or destroy data and can be incompatible with application code running during a rolling deployment.
5. A supervised queue worker process.

## Challenge: prepare a safe release checklist

Write a deployment checklist for a small Laravel application, including dependency install, frontend build, environment values, migrations, cache, workers, HTTPS, smoke tests, and rollback.

### Sample answer

1. Confirm PHP and extension requirements match Laravel 13 and package constraints.
2. Run automated tests and build frontend assets.
3. Supply production secrets securely and set APP_DEBUG=false.
4. Point the web root to public and enable HTTPS.
5. Take or confirm a database backup and review pending migrations.
6. Install locked Composer dependencies and deploy release artifacts.
7. Run migrations with --force only against the confirmed production database.
8. Build configuration/route/view caches as appropriate.
9. Restart queue workers and ensure the scheduler is active.
10. Smoke-test authentication, key pages, uploads, and queue processing; keep rollback steps ready.

## Key takeaways

- Match server PHP and extensions to the framework and package requirements.
- Expose only Laravel's public directory through the web server.
- Keep production configuration and secrets outside version control.
- Review migrations, backups, and rollback steps before changing production.
- Operate queue workers, scheduler, logs, backups, and health checks after release.

## Further reading

- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
- [Laravel installation requirements](https://laravel.com/docs/13.x/installation)
- [Laravel configuration](https://laravel.com/docs/13.x/configuration)
