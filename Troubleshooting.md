## Composer install / PHP extensions

Confirm PHP 8.3+ and required extensions (`pdo_mysql`, `mbstring`, `xml`, `curl`, `zip`, `openssl`, `intl`). Verify Composer 2.x and rerun `composer install`.

## Database connection

- Confirm MySQL is running and reachable.
- Verify `DB_HOST`, `DB_PORT`, database name, username, and password.
- Ensure the schema uses `utf8mb4`.
- Ensure the DB account has required privileges, including `TRIGGER` for migrations.
- Keep PHPUnit configured to a dedicated `_test` schema.

## Trigger migration failures

MySQL binary logging may reject trigger/function creation for a non-privileged account. Follow the migration notes in [[Database and Migrations]] and the repository TRD.

## Missing writable Laravel directories

If storage/framework cache, sessions, views, or storage/logs directories are missing after cloning, create them and ensure the web/CLI user has the appropriate permissions.

## Build errors

- Confirm Node.js satisfies the package `engines` range.
- Run `npm ci` from repository root.
- Inspect Vite output and ensure environment/config files are not accidentally excluded.

## Test results differ from documentation

The project task register distinguishes executed, source-verified, reported, and needs-verification evidence. Always rerun the exact suite in a clean environment and update the task register with the observed result; historical counts may refer to earlier revisions.
