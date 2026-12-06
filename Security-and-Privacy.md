## Security design

- Role-aware URL spaces and role context
- Server-side middleware and policies
- Patient access checks and tenant-aware workflows
- Session/role mismatch protection
- Password hashing and legacy hash migration support
- Optional email two-factor challenge
- Rate limiting and production safety checks
- Security headers and Content Security Policy
- Audit trail for sensitive administrative and clinical actions
- Database constraints and triggers for clinical/financial integrity

## Production safety

- Set `APP_ENV=production`
- Set `APP_DEBUG=false`
- Set `SESSION_SECURE_COOKIE=true`
- Use HTTPS
- Use strong environment-managed secrets
- Restrict database privileges
- Configure trusted mail, queue, scheduler, and storage
- Keep demo seeding disabled
- Never commit `.env`, credentials, or private keys

## Patient Terms & Privacy

The repository includes a first-time patient consent gate, recording notice version, timestamp, IP/user-agent metadata, and audit event. The current notice wording is an **unreviewed English draft**. Legal review and approved wording are required before launch; standalone Terms and Privacy pages and translated consent text are not confirmed.

## Clinical interaction checks

The interaction provider layer is fail-closed when unavailable. Bundled interaction data is demonstration-only and not clinically validated. Do not use it as an approved clinical decision support source.

## Security verification limitations

Check the task register for evidence level. PHP tests were listed but not executed in the latest audit; external integrations and production configuration require separate verification.
