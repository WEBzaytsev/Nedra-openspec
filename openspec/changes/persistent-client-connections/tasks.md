# Tasks

OpenSpec store: `nedra-openspec`. Application repo: `/home/hermes/nedra` (`WEBzaytsev/Nedra`). Start only after the three removal branches of `remove-hardware-factors-and-device-unlock` are merged and before release 6.0.0; tasks implement decisions D1–D7 in `design.md`. Stop at an open PR with green checks; merge, release, deploy and archive are separate steps after approval. Split by layer: backend → frontend → desktop → extension → docs → integration.

## 1. Backend

- [ ] 1.1 Add `ClientConnectionModel` (`client_connections`, columns in design decision 2, unique `(user_id, kind, client_key)`) and the schema number per D2; document the operator conversion step in `docs/UPDATING.md`. Verify a fresh data dir has the table at the chosen `user_version`, an older file is refused, and the documented conversion of a vault from the previous build opens and logs in.
- [ ] 1.2 Add `crud/connections.py`: create/re-bind by `device_id`, upsert by `installId`, list, rename (1–64 chars), revoke, revoke-others, retention cleanup of revoked rows after 30 days, grant digest check with expiry per D3 and rotation per D7. Verify with unit tests: owner isolation, re-bind without duplicate, expired grant refused, previous grant accepted once, any other reuse revokes.
- [ ] 1.3 Put `connection_id` into `_Session` in `vault_sessions.py` and drop the `desktop:<request>` label; add `revoke_connection` removing every live session with that id. Verify a revoked connection's token is refused on the next request.
- [ ] 1.4 Rework `api/endpoints/desktop.py`: start with `device_name`, `platform`, `device_id`, PKCE `challenge`, match code; `GET` describing the request; `answer` creating the connection and grant without opening a session; `poll` returning `connection_id` and `grant` once; `ticket` (60 s, single use); extend `POST /auth/login` with an optional ticket that binds the opened session to the connection and requires the username to be the connection's owner (no separate Desktop login endpoint). Delete the old session-copying approval and `DELETE …/{handle}`. Verify with `test_desktop_handoff` rewritten: approve, decline, expiry, ticket replay and late use, wrong password, ticket with another user's username, no session before the password, answer requires an unlocked web session.
- [ ] 1.5 Add `api/endpoints/connections.py` (`GET`, `PATCH`, `DELETE /{id}`, `DELETE`) and register it; delete `GET/DELETE /extension/sessions…`; make `login_extension` and the extension handoff upsert the record and stamp the session, and enforce D5 and D4 (administrator reset and deactivation revoke). Verify list shows both kinds with the required fields, foreign/unknown id → 404, removed paths → 404, extension revoke ends the live session.
- [ ] 1.6 Prove backup and restore: `nedra-admin snapshot`/`restore` with connection rows keep them; `.nedrabackup` export and import neither contain nor break on them. Verify on a seeded vault.
- [ ] 1.7 Run `uv run ruff check`, `ruff format --check`, import the app and the unit tests. Verify clean.

## 2. Frontend

- [ ] 2.1 `DesktopConnectPage`: show device name, platform and match code with Approve/Decline; remove its Revoke button. Verify in the browser that approve and decline reach the server and no handle is displayed.
- [ ] 2.2 `DesktopSessionPage`, `LoginPage`, `utils.js`: open the server window with a ticket on the regular sign-in form (username + master password); after lock or idle end show the form, not "reconnect" text. Verify unlock, wrong password, idle end → form.
- [ ] 2.3 Replace the extension tab of `SettingsModal` with the Connections screen (name, kind icon, created, last used, state, "this window" mark, rename, revoke, revoke-all-others, empty state, revoked tail); available in the Desktop server window. Verify with a Desktop and an extension record in a real browser, including RU and EN strings and keyboard operation.
- [ ] 2.4 `DesktopGate`, `serverMode`, `TopMenu`: launch with a grant reconnects with no Connect button; "Change server" and "Forget server" actions; address-changed message with prefilled link. Update `serverMode.test.js`. Verify `npm run lint`, unit tests, `npm run build`, and that no removed i18n key is referenced.

## 3. Desktop

- [ ] 3.1 `Cargo.toml` + `server.rs`: store the grant in the OS credential store (service `nedra-desktop`, account = origin) per D6; `server-choice.json` holds exactly `origin`, `selected`, `device_id`; no credential store → no save and a visible notice. Verify the extended unit test on the file contents and a run on a machine without a credential store.
- [ ] 3.2 `server.rs`: ticket flow on launch, rotation per D7, `selected` no longer cleared by lock or window close, "Disconnect" locks without revoking, "Forget server" revokes and wipes, `401 revoked` wipes and shows link entry, no redirect following with the grant. Verify against a local backend: first connect, relaunch with no link entry, server restart, revoke from the web list, redirect case.
- [ ] 3.3 `lock.rs`, `lib.rs`, `capabilities/default.json`: lock returns the window to the password form; register new commands and permissions. Verify `cargo check` and `cargo test` for `src-tauri`.

## 4. Extension

- [ ] 4.1 Show the backend's "connection revoked / password needed" answer in the popup and background unlock path (`session.ts`, locales RU/EN); no change to token storage. Verify the extension builds, typecheck and lint pass, and a revoked extension asks for the password again against a local backend.

## 5. Docs

- [ ] 5.1 Update `docs/EXTENSION.md`, `docs/UPDATING.md`, `docs/VAULT_FORMAT.md` (Sessions: connections, grant, ticket), `README.md`, `desktop/README.md`, CHANGELOG, including that Desktop now asks for the master password. Verify the removed endpoint names and the `desktop:` label no longer appear outside CHANGELOG history.

## 6. Integration and review

- [ ] 6.1 On one merged tree: backend lint/tests/imports, frontend lint/test/build, extension build, `cargo check`, production images run with Docker Compose. Record results with the tree SHA.
- [ ] 6.2 Real walk-through with a Desktop build against the Compose server: first connect by link and match code, close and relaunch without link or button, password unlock, lock → password form, server restart → relaunch works, revoke from the Connections screen → live Desktop session refused at once and grant answers revoked, extension unlock listed and revoked, address change. Verify with screenshots and the network log.
- [ ] 6.3 Open a PR from the integrated branch with green checks and request an independent review against `specs/client-connections/spec.md`. Do not merge, release, deploy or archive.

## 7. After approval (separate gated step)

- [ ] 7.1 Merge, publish images, apply the operator conversion on the lab host (snapshot first), deploy, verify health and login, then archive this change.
