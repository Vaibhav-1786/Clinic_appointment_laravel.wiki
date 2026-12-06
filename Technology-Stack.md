| Layer | Technology |
|---|---|
| Backend | PHP 8.3+ |
| Framework | Laravel 13 |
| UI rendering | Blade server-rendered views |
| CSS/UI | Bootstrap 5.3 |
| Frontend build | Vite 8 |
| JavaScript tests | Node.js test runner + jsdom |
| PHP tests | PHPUnit 12 |
| Database | MySQL 8 / PDO MySQL |
| Auth | Laravel session-based, role-segregated |
| Background work | Laravel database queue and scheduler |
| Optional identity | Google Identity Services for patient sign-in |
| Video | WebRTC signalling in Laravel; STUN and optional TURN |
| Localization | English, Hindi, Gujarati (partial) |

## Architecture characteristics

- A single Laravel monolith; no separate API tier or SPA.
- Controllers coordinate request handling; services contain business rules.
- Validation uses request classes and server-side checks.
- Authorization uses middleware, policies, and role context.
- Database constraints, triggers, and transaction logic protect integrity.
- Progressive enhancement: Blade forms with small feature-specific JavaScript modules.

See [[Architecture]] for the detailed system diagram and design notes.