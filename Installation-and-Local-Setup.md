## Requirements

- PHP 8.3+ with `mbstring`, `xml`, `curl`, `zip`, `pdo_mysql`, `openssl`, and `intl`
- Composer 2.x
- Node.js version allowed by `package.json` (20.19+, 22.13+, or 24+)
- npm
- MySQL 8.0 / InnoDB / `utf8mb4`
- MySQL user with schema privileges and `TRIGGER` privilege
- Web server or PHP development server

## Setup

Run from the repository root:

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Configure the database in `.env`, then:

```bash
php artisan migrate
php artisan db:seed
npm ci
npm run build
```

For local development:

```bash
php artisan serve
npm run dev
```

## Demo data warning

Demo seeders create fictional users and clinical demonstration data. They run only in local/testing environments and intentionally throw in production. Never run demo seeders against a production database, publish demo credentials, or point a local environment at a production database.

## PHPUnit database safety

The test configuration uses a separate database named `clinicconnect_test`. The test base refuses to run if the configured database name does not end in `_test`. Create and grant access to a dedicated test schema before running PHP tests.

## Migration notes

- Preview migrations with `php artisan migrate --pretend`.
- Inspect status with `php artisan migrate:status`.
- Use the migration runner normally; do not manually replay migration files.
- Certain migrations create triggers/functions. MySQL binary logging may require a privileged migration account or `log_bin_trust_function_creators=1`.
