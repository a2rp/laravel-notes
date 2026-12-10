# Chapter 066: Glossary, Review Questions, and Production Checklist

This final chapter reviews the Laravel course vocabulary and provides a practical checklist for planning a small production application. Use the glossary to look up unfamiliar terms, then answer the review questions without reading earlier chapters.

## 1. Glossary

- Artisan: Laravel's command-line tool.
- Authentication: verifying who is making a request.
- Authorization: deciding what an authenticated person may do.
- Blade: Laravel's server-side HTML template engine.
- Cache: temporary storage used to avoid repeating expensive work.
- Controller: application class that coordinates an HTTP request and response.
- CSRF: cross-site request forgery, where a browser is tricked into sending an unwanted request.
- Eloquent: Laravel's ORM for working with database records as models.
- Event: a representation of something meaningful that happened.
- Factory: a recipe for creating model instances, often with test data.
- Form Request: a request class that organizes validation and authorization.
- Middleware: code that inspects or modifies a request before or after a route.
- Migration: a version-controlled database schema change.
- Model: a class representing a domain record and its behavior.
- Policy: a class that organizes authorization rules for a model.
- Queue: a system for processing work outside the current web request.
- Resource: a class that shapes model data for an API response.
- Route: a mapping between an HTTP method/path and application behavior.
- Scope: a reusable query condition on an Eloquent model.
- Seeder: code that inserts repeatable initial or demo data.
- Service container: Laravel's dependency resolver and object factory.
- Session: server-side per-user state associated with a browser cookie.
- Vite: the frontend asset development server and build tool.
- WebSocket: a persistent two-way connection used for real-time communication.

## 2. Practice exercises

1. Explain a Laravel request path from route matching to the final HTML response.
2. List the minimum protections for a create form that writes a database record.
3. Explain how you would find and fix an N+1 query.
4. Name a safe test for a private API endpoint.
5. A production deployment fails after a schema change. Name the evidence and recovery steps you would check first.

### Exercise answers

1. The router matches the method and path, middleware runs, a controller coordinates the action, models/services access data, and a Blade view is rendered into the response.
2. Validate input, include CSRF protection for a browser form, authenticate where required, authorize the action, and persist only validated fields.
3. Inspect query counts, eager load the needed relationships, compare query count and response time, and verify the page still returns the intended data.
4. Use a feature test with an authenticated user and assert both allowed and denied access; use a fake for any external dependency.
5. Check release logs, exception details, current migration state, database backups, and the rollback plan. Avoid rerunning destructive changes until the environment and data state are confirmed.

## 3. Review questions

1. How do a route, controller, model, and view work together?
2. Why should Blade's escaped output be the default for text?
3. What is the difference between a migration and a seeder?
4. How do authentication and authorization differ?
5. What is the purpose of a Form Request?
6. Why should a query sort key use an allowlist?
7. When does eager loading help?
8. What does a transaction guarantee for related database writes?
9. Why should queued jobs be idempotent?
10. What does an API Resource protect?
11. Why should APP_DEBUG be false in production?
12. What should be checked before running a production migration?

### Answers

1. A route matches the request; a controller coordinates application behavior; a model reads or changes domain data; a view renders HTML for a browser.
2. Escaping displays user-controlled text instead of allowing it to execute as markup or script.
3. A migration changes schema; a seeder inserts data.
4. Authentication identifies the user; authorization checks the user's permission for an action.
5. It centralizes validation, custom messages, and optionally request authorization.
6. Column identifiers are not ordinary bound values and arbitrary input may change the query structure.
7. When rendering related models in a collection to avoid one extra query per row.
8. The writes commit together or roll back together.
9. A retry can run more than once, so repeated execution should not duplicate or corrupt side effects.
10. It defines which fields are included in an API response.
11. Debug output can reveal source paths, SQL, environment values, and other internals.
12. Confirm the target environment, review the migration, understand locks/data changes, and verify backups and rollback steps.

## 3. Production readiness checklist

### Code and data

- Automated tests pass in CI.
- Validation and authorization cover every write and private read.
- Database constraints enforce important invariants.
- Queries paginate large data and eager load needed relationships.
- Migrations are reviewed and tested against a safe copy.
- Backups and restore procedures are tested.

### Secrets and security

- APP_DEBUG is false.
- Secrets are supplied by a secure environment or secret manager.
- HTTPS and secure cookies are enabled.
- Public document root points to public.
- Tokens and passwords are never logged.
- Rate limits, CSRF protection, file validation, and authorization are tested.
- Dependencies are reviewed and updated.

### Operations

- Queue workers run under supervision and are monitored.
- The scheduler is invoked reliably.
- Cache, session, and storage drivers suit the deployment topology.
- Logs and errors are monitored without exposing private data.
- Health checks and alerts are configured.
- A rollback plan exists and the release is smoke-tested.

## 4. Final challenge: explain your architecture

Choose a small application and describe its route structure, data model, validation, authorization, response layer, tests, queue needs, and deployment plan. Identify one assumption you would verify before production.

### Sample answer

For a personal task manager, authenticated resource routes call a TaskController. Each Task belongs to a User, with a foreign key and database constraints. Form Requests validate title, description, and due date. A TaskPolicy checks ownership for updates and deletion. Blade views render the browser interface with escaped output, CSRF tokens, validation errors, and pagination. Feature tests cover guest redirects, owner access, non-owner denial, invalid input, and database writes. Reminder email runs through a queue. Deployment uses HTTPS, APP_DEBUG=false, secure secrets, reviewed migrations, supervised workers, backups, logs, and a tested rollback plan. Before production, verify the host's PHP version and database behavior against the chosen Laravel release.

## Further reading

- [Laravel documentation](https://laravel.com/docs/13.x)
- [Laravel deployment](https://laravel.com/docs/13.x/deployment)
- [Laravel testing](https://laravel.com/docs/13.x/testing)

