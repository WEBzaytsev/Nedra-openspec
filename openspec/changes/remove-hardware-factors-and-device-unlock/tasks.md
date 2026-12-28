# Tasks

OpenSpec store: `nedra-openspec`. Application repo: `/home/hermes/nedra` (`WEBzaytsev/Nedra`), base `main` at `dc4730b`. Stop at an open PR with green checks; merge, release, deploy and archive are separate steps after approval.

## 1. Backend

- [ ] 1.1 Delete `webauthn.py`, `security_key_client.py`, `crud/security_factor.py`, `crud/device_unlock.py`, `api/endpoints/security.py`; remove their routers, `deps.py` providers, `Challenges` in `main.py`, `UseHandoff` (if no producer remains) and the `webauthn_rp_ids` setting. Verify with `uv run python -c "import main"` and a search for the deleted module names.
- [ ] 1.2 Remove factor parameters and branches from `crud/auth.py`, `crud/master_password.py`, `api/endpoints/{auth,users,password,master_password,meta}.py` (login challenge, `security_key_*` fields, `factors.step_up` calls, `_HARDWARE_STEP_UP_REQUIRED`, device-unlock login and policy hooks, feature flags). Verify with `uv run ruff check` and by importing the app.
- [ ] 1.3 Remove `second_factor` labels/branches, `wrap/unwrap_*factor*`, `SecurityKeySlot`, device-unlock wrapping and `new_factor_key` from `helpers.py`; remove the four models, the `SecurityKey*`/`DeviceUnlock*`/step-up schemas from `models.py` and `schemas.py`. Verify password-only key wrapping bytes equal the pre-change output for fixed inputs.
- [ ] 1.4 Remove factor and step-up paths from `cli.py` (including `security_key_step_up` and the backup assertion); set `SCHEMA_VERSION = 11` in `storage.py`; drop `fido2` from `pyproject.toml` and refresh `uv.lock`; remove `WEBAUTHN_RP_IDS` from `docker-compose.prod.yml`. Verify a fresh data dir yields `user_version` 11 with none of the four tables and that a schema-10 file is refused.
- [ ] 1.5 Write the offline conversion as operator steps in `docs/UPDATING.md` and prove them: create a vault with the pre-change code at `dc4730b` (admin plus one member), convert it with the documented commands, open it with the new build, log in with both accounts and decrypt an entry; also prove the procedure aborts when a table has a row.

## 2. Desktop

- [ ] 2.1 Remove `security_key.rs`, `biometric.rs`, `native/biometric.swift`, `desktop_core/security_key.py`, `desktop_core/biometric.py` and their registrations in `lib.rs`, `commands.rs`, `native.rs`, `build.rs`, `capabilities/default.json`, `core.spec`, `desktop_core/server.py`, `entry.py`; drop `fido2` from `requirements-desktop.*`. Verify `cargo check` for `src-tauri` and the sidecar starts against the new backend.

## 3. Extension

- [ ] 3.1 Remove security-key and device-unlock strings from `_locales/{en,ru}/messages.json` and any popup/background branch that handled the "needs a security key" handoff. Verify the extension builds and connects to a local backend through the approval flow.

## 4. Frontend

- [ ] 4.1 Delete `SecurityKeyDialog`, `SecurityKeyPrompt`, `lib/securityKey.js`, `lib/securityStepUp.js`, `platform/biometric.js`; remove their use and the factor fields from `LoginPage`, `PreferencesPage`, `TopMenu`, `App`, `SettingsModal`, `RecoveryCodeDialog`, `PasswordChangeDialog`, `routes.jsx`, `model/{masterPassword,users,passwords}.js`, `platform/index.js`, `lib/errorMessage.js` (+ its test), and RU/EN i18n entries. Verify `npm run lint`, the unit tests and `npm run build`, and that no removed i18n key is referenced.
- [ ] 4.2 Run the built web app against the new backend and walk login, forced temporary-password change, password change, recovery code, user reset/disable and backup export, checking the browser console and network log for removed fields or 404s on removed routes.

## 5. Docs, release and CI

- [ ] 5.1 Update `README.md`, `SECURITY.md`, `CONTRIBUTING.md`, `docs/{VAULT_FORMAT,UPDATING,EXTENSION}.md` (tables and key-hierarchy text, schema 11, removed flows and troubleshooting lines), add a 6.0.0 CHANGELOG entry (history entries stay), bump versions to 6.0.0 in the files the 5.0.8 release commit `aeba3fc` touched, and remove removed-feature steps from `.github/workflows/*`. Verify the repository search from the spec returns nothing outside CHANGELOG.

## 6. Integration and review

- [ ] 6.1 On one merged tree: backend import and lint, frontend lint/test/build, extension build, `cargo check`, a Docker Compose run of the production images built locally, the repository search from the spec, and the 1.5 conversion proof. Record the results with the tree SHA.
- [ ] 6.2 Open a PR from the integrated branch with green required checks, and request an independent review against `specs/account-authentication/spec.md`. Do not merge, release, deploy or archive.

## 7. After approval (separate gated step)

- [ ] 7.1 Merge, publish 6.0.0 images, convert the production vault on the lab host with the documented offline steps (snapshot first), deploy, verify `https://app.nedra.zip` health and login with the operator account, then archive this change.
