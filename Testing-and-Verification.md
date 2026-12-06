## JavaScript tests

```bash
npm ci
npm run test:js
```

The source task register reports **60/60 JavaScript tests passed** in a scratch copy during the 2026-12-05 audit.

## Frontend build

```bash
npm run build
```

The same audit reports the Vite production build succeeded.

## PHP tests

```bash
vendor/bin/phpunit --exclude-group concurrency
vendor/bin/phpunit --group concurrency
vendor/bin/phpunit --group migration
```

The project task register lists 1,105 PHPUnit tests, including feature, concurrency, migration, and terms-consent tests. The latest audit listing does **not** confirm that the PHP suite was executed; a MySQL-backed run is still pending.

## Test database protection

PHPUnit uses `clinicconnect_test`. Tests refuse to run if the database name does not end in `_test`. Do not disable this safety guard or point tests at production.

## Security/dependency audits

```bash
npm audit
composer audit
```

`npm audit` is reported as zero vulnerabilities in the documented scratch run. `composer audit` was not run because Packagist was unreachable in that audit environment.

## Evidence discipline

Record exact commands, test counts, exit codes, database version, and whether tests ran against a scratch copy or the delivered tree. Do not describe source-verified code as runtime-verified. Do not mark browser, SMTP, TURN, or physical-device tests as passed unless they were actually performed.
