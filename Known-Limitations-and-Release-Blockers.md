This page summarizes the limitations recorded in the supplied source documentation. Recheck `docs/Tasks.md` for the latest evidence and status.

## Blocked or awaiting owner action

- **Licensed drug-interaction provider:** no approved vendor or adapter is connected; local/demo interaction data is not clinically validated.
- **Milestone 12 hardening and data-import rehearsal:** paused pending explicit owner approval.
- **Legal review:** Patient Terms & Privacy notice is an unreviewed English draft.
- **Admin cross-clinic sharing setting:** the task register identifies a missing admin UI.
- **Staff invitation flow:** pending task register items describe invitation workflow gaps; consult the current task register for exact acceptance criteria.

## Needs verification

- Full MySQL 8 PHP test execution
- Real SMTP delivery
- Real TURN relay and WebRTC behaviour
- Hindi/Gujarati native-speaker review
- Browser testing beyond the documented Chromium coverage
- Production data migration rehearsal and rollback evidence
- Google Sign-In with real configuration
- Physical-device or real deployment checks as applicable

## Product limitations

- Billing is manual; no payment gateway.
- No AI functionality in the current product.
- Localization coverage is partial and focused on Tier-1 screens.
- The current repository is an in-progress migration and is not yet verified as a full replacement of the legacy app.

## Release rule

A feature being present in source is not proof that it is production-ready. Keep release status evidence-based and list unresolved gates explicitly.
