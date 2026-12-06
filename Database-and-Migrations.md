## Database

- MySQL 8.0
- InnoDB
- `utf8mb4`
- Dedicated test schema: `clinicconnect_test`
- Migration user requires the `TRIGGER` privilege

## Schema and application integrity

The project uses Eloquent models, foreign keys, database triggers, unique/guard rows, and transactional services to enforce rules such as appointment slot integrity and financial record consistency.

## Migration commands

```bash
php artisan migrate --pretend
php artisan migrate
php artisan migrate:status
```

## Seeders

```bash
php artisan db:seed
php artisan db:seed --class=ClinicalReferenceDemoSeeder
```

Use demo seeders only in local/testing. Production seeding must not introduce demo users or clinical sample data.

## Migration caution

Some migrations create database triggers/functions. On MySQL with binary logging, migration execution may require a privileged account or `log_bin_trust_function_creators=1`. Review migration output and deployment notes before applying changes to a live database.