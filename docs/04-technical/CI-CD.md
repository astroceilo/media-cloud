# Continuous Integration and Delivery

## Goals

Automate repeatable quality checks for every change and make production releases deliberate and reversible. CI must not require production credentials, production media, or access to the production database.

## MVP pipeline

### Pull requests and pushes

1. Check out the repository and install the PHP and Node versions declared by the project.
2. Install Composer dependencies from the lock file (`composer install`).
3. Install frontend dependencies from the lock file (`npm ci`).
4. Prepare a disposable test environment and run database migrations needed by tests.
5. Run PHPUnit/Laravel tests (`php artisan test`).
6. Run PHP formatting check (`./vendor/bin/pint --test`).
7. Run frontend lint/type checks when configured.
8. Build production frontend assets (`npm run build`).
9. Optionally run configured static analysis after its baseline and rules are agreed.

Do not add a check to CI until the corresponding script/configuration exists in the repository. Keep CI output actionable and avoid printing environment secrets.

## Branch and review policy

- Use feature branches for changes; do not develop directly on the production branch.
- Open a pull request for review before merging.
- Require the applicable CI checks to pass.
- Review migrations, authorization changes, upload/storage changes, and public URL changes explicitly.
- Keep commits focused and update documentation when behavior or architecture changes.

## Secrets and environments

- Store deployment credentials in the CI provider's encrypted secrets, never in repository files.
- Use separate credentials and configuration for local, staging, and production.
- CI tests use synthetic data and isolated services.
- Restrict deployment credentials to the minimum permissions required.
- Do not expose secrets in shell tracing, build logs, artifacts, or error output.

## Deployment approach

For the MVP, deployment may be a controlled manual release using SSH/hosting tools if automated deployment is not yet reliable or supported by the hosting plan. CI validation and production deployment are separate concerns. Do not assume a particular Hostinger deployment API or runner capability.

Before each release, follow `../06-operations/DEPLOYMENT.md`: verify runtime compatibility, back up database and media, build assets, deploy code, run reviewed migrations, verify storage permissions, and perform smoke tests.

## Rollback

- Keep the previous known-good release available where the hosting layout supports it.
- Prefer rolling back application code over attempting an unsafe reverse migration.
- Treat database migrations as forward-compatible where practical; destructive schema changes require a specific recovery plan.
- Restore database/media backups only under the documented recovery procedure and after assessing data-loss implications.

## Future improvements

Automated staging deployment, dependency vulnerability scanning, static analysis, and production deployment automation can be added when the repository and hosting environment are ready. These are not assumed to exist in the MVP baseline.
