## Production baseline

- PHP 8.3+
- Laravel 13
- MySQL 8 with InnoDB and `utf8mb4`
- HTTPS web server and PHP-FPM
- Queue worker under process supervision
- Cron-driven Laravel scheduler
- Correct session, cache, queue, filesystem, mail, and database configuration

## Queue and scheduler

Development commands:

```bash
php artisan queue:work
php artisan schedule:work
```

Production scheduler example:

```cron
* * * * * php /path/to/ClinicConnect/artisan schedule:run
```

Run queue workers under a process supervisor and monitor failures, queue wait, and delivery status.

## Release sequence

1. Review the latest task register and release blockers.
2. Back up the database and uploaded files.
3. Validate environment configuration and production safety checks.
4. Preview migrations.
5. Apply migrations with a database account that has required trigger privileges.
6. Build frontend assets.
7. Deploy application code and assets.
8. Restart queue workers and clear/rebuild Laravel caches as appropriate.
9. Verify health endpoint, login, role access, appointment workflow, mail, scheduler, and queue.
10. Monitor logs and audit events.

## External services

- SMTP delivery is not verified by local source/build tests.
- Google Sign-In requires a configured client ID and real callback/service verification.
- WebRTC/TURN needs real relay infrastructure and network/device testing.
- Licensed drug-interaction integration is blocked pending provider approval.

Do not call the system production-ready until mandatory integrations, data migration rehearsal, security review, and end-to-end deployment checks have passed.
