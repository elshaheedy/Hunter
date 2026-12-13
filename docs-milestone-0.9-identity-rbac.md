# Hunter 0.9.0 — Identity, Access Control & SOC Workflow

## Included in this release

- Individual email/password accounts with PBKDF2-HMAC-SHA256 password hashes (310,000 rounds and per-password random salt).
- Opaque random bearer sessions stored only as SHA-256 token hashes in the database; sessions expire after 12 hours and can be revoked at logout.
- Bootstrap administrator created from `HUNTER_BOOTSTRAP_ADMIN_EMAIL` and `HUNTER_BOOTSTRAP_ADMIN_PASSWORD` only when that email does not already exist.
- Roles: `admin`, `soc_manager`, `senior_analyst`, `analyst`, `read_only`.
- API enforcement: unauthenticated API requests are denied; read-only users cannot make state-changing requests; connector administration and findings ingestion require senior analyst or higher; user/configuration/audit administration requires admin; analysts can launch finding investigations.
- Admin user management UI and API: create users, assign roles at creation, enable/disable accounts, list users and last login.
- Audit events for login/logout, user creation/updates and central configuration updates.
- Web portal login/logout and session bearer injection.
- Chrome Central accepts individual user email/password login and stores the returned user session. Legacy shared extension token remains temporarily accepted for migration compatibility.
- Existing database tables and volumes are retained; new auth tables are additive through SQLAlchemy `create_all`.

## Bootstrap and upgrade

Add these two values to the existing `.env` before starting 0.9.0:

```dotenv
HUNTER_BOOTSTRAP_ADMIN_EMAIL=admin@your-lab.local
HUNTER_BOOTSTRAP_ADMIN_PASSWORD=replace-with-a-long-unique-password
```

Use a unique password of at least 16 characters. Keep the existing `HUNTER_CONFIG_ENCRYPTION_KEY`, PostgreSQL password, Redis password, and all integration configuration unchanged. The bootstrap password is used only if the specified email does not already exist. Once the administrator can log in, remove the bootstrap password from `.env` and restart the API; do not delete the admin account.

Rebuild with the same Compose project name and existing volumes. Do not use `down -v`.

## API endpoints

- `POST /api/v1/auth/login`
- `GET /api/v1/auth/me`
- `POST /api/v1/auth/logout`
- `GET /api/v1/users` (admin)
- `POST /api/v1/users` (admin)
- `PATCH /api/v1/users/{user_id}` (admin)
- `GET /api/v1/audit` (admin)

## Important limitations / migration notes

- The Chrome extension now supports individual account login, but legacy shared `HUNTER_EXTENSION_TOKEN` authentication remains accepted temporarily. Remove that compatibility path in a later hardening release after all clients are migrated.
- This release does not yet implement tenant isolation or per-user ownership/visibility for findings, cases and chat conversations. The current SOC workspace data remains shared across authenticated users; do not treat RBAC as tenant separation.
- Browser bearer sessions are held in localStorage (web) and Chrome extension local storage. Use only on trusted workstations and HTTPS for remote access; an XSS compromise could expose a browser-held session.
- No MFA, SSO/OIDC, password reset flow, refresh tokens, rate limiting, lockout policy, or administrator password rotation UI is included yet.
- Session lifetime is 12 hours. Disabling a user prevents new requests because the session is checked against the active user record on every request.
- Production deployment still requires HTTPS, managed secrets, backups, security review, and removal of the legacy shared token.
