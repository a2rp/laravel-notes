# Chapter 065: Laravel 13 Upgrade Planning and Version Compatibility

Framework upgrades keep an application supported and secure, but they can change dependencies, defaults, or behavior. An upgrade should be planned, tested, and deployed as a controlled change rather than performed directly on production.

## 1. Inventory the current application

Before upgrading, record:

- Current Laravel and PHP versions.
- Composer packages and their constraints.
- Frontend dependencies and build tools.
- Database engine and extensions.
- Custom providers, middleware, commands, and framework integrations.
- Queue, cache, mail, storage, and broadcasting drivers.

Run the current test suite and make sure the baseline is green. Commit or tag a known-good state and back up production data.

## 2. Read official upgrade guidance

Use Laravel's version-specific upgrade guide and release notes. Check the target version's PHP and extension requirements; Laravel 13 requires PHP 8.3 or newer according to its official installation requirements. Review package compatibility and replacement or deprecation notices.

Do not rely on a generic online checklist for all versions. Upgrade instructions can differ between consecutive releases. Follow the official path from the application's current version to the target.

## 3. Update dependencies in a branch

Create a dedicated upgrade branch. Update Composer requirements and packages according to the target version's guide. Then resolve JavaScript dependency changes and rebuild frontend assets.

Use Composer's dependency resolution to identify incompatible constraints. Do not force a dependency update without reviewing the resulting package changes. Read release notes for packages that provide authentication, queues, databases, or frontend scaffolding.

## 4. Migrate application code

Apply required code changes incrementally. Review configuration files and starter-kit changes against the target skeleton, but do not overwrite customized settings blindly. Check custom middleware registration, service providers, event discovery, route setup, exception handling, and testing helpers.

Search for deprecated APIs and run static analysis or code searches where available. Add focused tests around behavior that changed or relies on framework internals.

## 5. Verify and deploy safely

Run the complete test suite, database migrations against a safe copy, frontend production build, static analysis, and smoke tests. Test queues, mail, file storage, authentication, authorization, and scheduled commands.

Deploy first to a staging environment with production-like dependencies. Confirm backups and rollback procedures. Some schema changes are not reversible, so use an expand-and-contract migration plan and preserve compatibility during rolling releases.

## Practice

1. Name five items to inventory before an upgrade.
2. Where should version-specific upgrade steps come from?
3. Why should upgrades happen on a separate branch?
4. What is expand-and-contract migration planning?
5. Name three production behaviors to test in staging.

### Answers

1. Framework/PHP versions, package constraints, database, custom providers, and queues/storage/frontend configuration.
2. Laravel's official upgrade guide and release notes for the exact target version.
3. It keeps the upgrade reviewable and provides a clean rollback point.
4. Add compatible schema first, deploy code that can work with old and new structures, migrate data, then remove old structures later.
5. Authentication, queues, mail, uploads, scheduled tasks, migrations, and external integrations are examples.

## Challenge: plan a Laravel 13 upgrade

Write a plan for a project on an earlier Laravel version. Include inventory, official docs, branch strategy, Composer changes, migration safety, test coverage, staging, deployment, and rollback.

### Sample answer

1. Capture current Laravel/PHP versions and dependency inventory.
2. Run tests and record a passing baseline.
3. Read the official upgrade guide for every version transition and the Laravel 13 PHP requirements.
4. Create a dedicated branch and update Composer dependencies in small reviewed steps.
5. Apply framework and package migration changes without overwriting custom configuration.
6. Run automated tests, static analysis, database migration tests, and frontend production build.
7. Deploy to staging and exercise auth, mail, queues, storage, scheduling, and external APIs.
8. Back up production data and prepare a rollback release.
9. Deploy using the reviewed migration sequence and monitor error rates, logs, and workers.

## Key takeaways

- Inventory the application and establish a passing baseline before upgrading.
- Follow the official guide for each version transition.
- Review dependency, configuration, and application-code changes.
- Test schema and integrations in a safe production-like environment.
- Plan backups, staged releases, and rollback before production changes.

## Further reading

- [Laravel 13 upgrade guide](https://laravel.com/docs/13.x/upgrade)
- [Laravel installation requirements](https://laravel.com/docs/13.x/installation)
- [Laravel release notes](https://laravel.com/docs/13.x/releases)
