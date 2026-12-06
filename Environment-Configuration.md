Copy `.env.example` to `.env` and use deployment-managed secrets. Never commit `.env` or production credentials.

## Core application

- `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`
- `APP_LOCALE`, `APP_FALLBACK_LOCALE`
- `BCRYPT_ROUNDS`
- `LOG_CHANNEL`, `LOG_STACK`, `LOG_LEVEL`

Production should use `APP_ENV=production`, `APP_DEBUG=false`, and a public HTTPS `APP_URL`.

## Database

- `DB_CONNECTION`
- `DB_HOST`
- `DB_PORT`
- `DB_DATABASE`
- `DB_USERNAME`
- `DB_PASSWORD`

## Session and role cookies

- `SESSION_DRIVER`, `SESSION_LIFETIME`, `SESSION_ENCRYPT`
- `SESSION_SECURE_COOKIE`, `SESSION_SAME_SITE`
- `SESSION_COOKIE_PATIENT`, `SESSION_COOKIE_DOCTOR`
- `SESSION_COOKIE_RECEPTIONIST`, `SESSION_COOKIE_ADMIN`

Production must set `SESSION_SECURE_COOKIE=true`.

## Cache, queue, and filesystem

- `CACHE_STORE`
- `QUEUE_CONNECTION`
- `FILESYSTEM_DISK`

## Mail

- `MAIL_MAILER`, `MAIL_SCHEME`, `MAIL_HOST`, `MAIL_PORT`
- `MAIL_USERNAME`, `MAIL_PASSWORD`
- `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME`

Use log mail only for local development.

## Clinic and optional integrations

- `AUTH_ONBOARDING_EXPIRE_MINUTES`
- `CLINIC_TIMEZONE`
- `GOOGLE_CLIENT_ID`
- `INTERACTION_PROVIDER`, `INTERACTION_ADAPTER`
- `INTERACTION_API_URL`, `INTERACTION_API_KEY`, `INTERACTION_API_TIMEOUT`
- `SEED_DEMO_PASSWORD` (local-only)

## Video / WebRTC

- `VIDEO_JOIN_EARLY_MINUTES`
- `VIDEO_JOIN_LATE_MINUTES`
- `VIDEO_POLL_INTERVAL_MS`
- `VIDEO_STUN_URLS`, `VIDEO_TURN_URLS`
- `VIDEO_TURN_SECRET`, `VIDEO_TURN_TTL_SECONDS`
- `VIDEO_SIGNAL_RETENTION_HOURS`

## QR profiles

- `PUBLIC_BASE_URL` (falls back to `APP_URL`; request Host header is not trusted)

## Configuration gaps

The source docs identify optional configuration read by the app but not yet listed in `.env.example`: `VOICE_RETENTION_DAYS`, `ID_RECOVERY_TTL_MINUTES`, `ID_RECOVERY_FORCE_HTTPS`, `PHONE_BOOKING_DEFAULT`, and optional auth table/model/guard overrides. Check `config/clinicconnect.php` and the README before deployment.
