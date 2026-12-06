# Project Overview

## What is ClinicConnect?

ClinicConnect is a role-aware clinic management platform intended to support the outpatient journey—from clinic discovery and appointment booking to front-desk operations, clinical documentation, billing, notifications, and administration.

The current repository is a **Laravel migration in progress** of an earlier Flask + React + Vite application.

## Product goals

- Prevent appointment double-booking with database-backed slot controls.
- Enforce role-based access to screens and patient data.
- Keep clinical and financial records auditable and integrity-protected.
- Support waitlists, reminders, and OPD queue workflows.
- Provide a simple deployment model based on Laravel, MySQL, queue workers, and a scheduler.
- Offer English, Hindi, and Gujarati localization, with coverage currently partial.

## User roles

- **Patient:** Discover clinics/doctors, request appointments, access personal records and invoices, manage family-related patient workflows.
- **Doctor:** Manage schedules and consultations, record vitals/diagnoses/prescriptions/notes, handle queue and clinical workflows.
- **Receptionist:** Support front-desk appointments, walk-ins, queue operations, and clinic workflow.
- **Administrator:** Manage clinic/doctor onboarding, verification, staff, documents, audit, analytics, alerts, and administrative settings.

## Product status

Feature implementation status is source-verified in the project task register; this is not the same as a full production verification. Consult [[Known Limitations and Release Blockers]] and [[Testing and Verification]] before planning a release.
