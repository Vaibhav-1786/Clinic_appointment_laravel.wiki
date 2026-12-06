The repository uses separate role URL spaces and server-side authorization. Exact route and feature availability should be checked in `routes/` and the controllers.

## Patient

- Registration and sign-in, password reset/change, optional email two-factor challenge
- Clinic and doctor discovery
- Appointment requests, booking status, rescheduling and cancellation
- Patient profile and family-member workflows
- Health timeline and clinical record access
- Patient-visible notes and consent-related workflows
- Invoices, manual payment information, receipts, insurance documents
- Waitlist and appointment reminders
- Second-opinion and assistance-request features
- Voice messages and video consultation entry points
- Doctor QR profile discovery

## Doctor

- Doctor dashboard and clinic settings
- Schedule, appointment and queue management
- Consultation workflows
- Vitals, diagnoses, prescriptions, clinical notes and addenda
- Care checklist and note templates
- Patient-visible notes
- Cross-clinic history, subject to sharing and access rules
- Medicine catalogue screens
- Voice dictation and video consultations
- Billing/consultation fee workflows

## Receptionist

- Front-desk appointment operations
- Walk-ins and OPD queue
- Phone booking
- Appointment and clinic workflow support
- Queue priorities, token handling and waitlist operations
- Reminder and notification operations where permitted

## Administrator

- Clinic and doctor onboarding/application management
- Doctor verification and badges
- Staff and permissions
- Documents and medicine catalogue administration
- Audit logs, analytics and alerts
- Clinic management and administrative billing views

## Scope cautions

- Billing is manual; no payment gateway is included.
- Drug-interaction data currently includes demonstration data only; a licensed provider is not connected.
- AI functionality is not part of the current product; former AI help assistants were removed.
- Some features are implemented but still require real-service, browser, or device verification.
