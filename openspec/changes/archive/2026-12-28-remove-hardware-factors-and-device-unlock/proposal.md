# Proposal

## Why

Nedra supports two optional unlock mechanisms beyond the master password: hardware security keys (WebAuthn/FIDO2 with PRF) and device unlock (browser WebAuthn/PRF device keys and macOS Touch ID / Secure Enclave). They add about 3,700 lines in the backend alone plus a frontend dialog set, a desktop native bridge (Rust, Swift, Python `fido2`), CLI and extension handoff paths, request fields on every sensitive endpoint, and four database tables.

There are no external clients, and the only production vault (`app.nedra.zip`, schema 10) has zero rows in all four tables. Nobody depends on these mechanisms, so keeping them costs surface and review time and buys nothing. The product should authenticate with the master password only.

## What Changes

- **BREAKING** Remove hardware security keys completely: enrolment, removal, login challenge, step-up assertion on sensitive actions, key-wrapped factor keys in the account key hierarchy, WebAuthn verification, and the CLI, extension and desktop paths that serve them.
- **BREAKING** Remove device unlock completely: browser device unlock, native Touch ID / Secure Enclave unlock, the password-confirmation policy, and their endpoints, tables, UI and desktop bridge.
- **BREAKING** Remove the request and response fields they introduced (`security_key_assertion`, `security_key_required`, `security_key_challenge`, device-unlock assertion fields), the `/security` endpoints, the `security-factor-step-up` and device-unlock feature flags, the `use_handoff` error, and the `WEBAUTHN_RP_IDS` setting.
- **BREAKING** Raise the SQLite schema from 10 to 11: the four tables (`user_security_keys`, `user_device_unlock_policies`, `user_device_unlocks`, `user_native_device_unlocks`) leave the schema. The runtime refuses schema 10, as it already refuses every non-current schema; there is no migration code, alias or fallback. The single existing vault is converted once by an offline operator step documented in `docs/UPDATING.md`.
- Drop the `fido2` dependency (backend and desktop core) and the desktop Swift/Rust biometric and security-key modules and their Tauri capabilities.
- Remove every user-visible mention (UI strings in RU/EN, extension locales, README, SECURITY, CHANGELOG entry for the removal, docs).
- Release as Nedra 6.0.0 so the schema boundary is visible in the version.

Not changed: master-password login, recovery codes, administrator-assisted reset, forced temporary-password change, MCP service accounts, ACLs, backups, browser-approved Desktop connections, the extension pairing flow that does not involve a hardware factor.

## Capabilities

### New Capabilities

- `account-authentication`: the observable contract for how a human account proves its identity (master password only), including the absence of any hardware-factor or device-unlock path.

### Modified Capabilities

(none — the store has no canonical specs yet)

## Impact

- Backend: `webauthn.py`, `security_key_client.py`, `crud/security_factor.py`, `crud/device_unlock.py`, `api/endpoints/security.py`, factor parameters in `crud/auth.py`, `crud/master_password.py`, `api/endpoints/{auth,users,password,master_password,deps,meta}.py`, `helpers.py` wrapping helpers, `models.py`, `schemas.py`, `settings.py`, `cli.py`, `storage.py` (schema 11), `pyproject.toml`/`uv.lock`.
- Frontend: `SecurityKeyDialog`, `SecurityKeyPrompt`, `lib/securityKey.js`, `lib/securityStepUp.js`, `platform/biometric.js`, login/preferences/top-menu usage, models, i18n RU/EN.
- Desktop: `security_key.rs`, `biometric.rs`, `native/biometric.swift`, `desktop_core/security_key.py`, `desktop_core/biometric.py`, `lib.rs`, `build.rs`, capabilities, core spec, requirements.
- Extension: locale strings and the "needs a security key" handoff path.
- Docs and config: README, SECURITY, CHANGELOG, `docs/{VAULT_FORMAT,UPDATING,EXTENSION}.md`, `docker-compose.prod.yml`, CI where it references the removed parts.
- Production: `app.nedra.zip` vault converted offline (4 empty tables dropped, `user_version` 11) and redeployed with 6.0.0 images; separate gated step after review.
