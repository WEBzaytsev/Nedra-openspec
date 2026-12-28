# Design

## Context

Evidence: the research report `nedra-connections-research.md` (code read at `dc4730b`, no build run). Facts the design depends on:

- Desktop stores `{origin, selected}` only (`server.rs:67-73`); the session token is in process memory, revoked on exit, window close and lock.
- Today's approval (`answer_desktop_handoff`, `vault_sessions.py:286-318`) copies the open FULL web session; the master password is never typed in Desktop.
- The vault key exists only in server memory of an unlocked session (`docs/VAULT_FORMAT.md`, `docs/UPDATING.md`). All sessions die with the server. A client credential therefore cannot open the vault by itself.
- Sessions idle out after 120 s by default and at 12 h at most (`storage.py:63`, `vault_sessions.py:18`). Extension sessions are `Scope.EXTENSION`, one per `installId`.
- Nedra has no migrations: a schema change is a documented offline conversion (`storage.py:139-185`).
- Tunnly is the reference for the grant lifecycle: hashed one-time approval code, short code shown on both screens, rotating refresh with reuse detection, list and revoke screen. Not copied: Tunnly's JWT and its single-server model.

## Decisions

1. **Grant is not an unlock (variant B).** A connection record plus a long-lived grant answers "which known device is this"; the master password still unlocks. Desktop becomes stricter than today (today's approval needs no password in Desktop). Variant C (join an already unlocked vault without a password) is not specified: a stolen grant plus any open session would open the vault without a password. Variant D (wrapped vault key stored on the server) is rejected: it breaks "the key lives in memory only" and recreates the device unlock being removed.
2. **Persistent record, in-memory sessions.** New table `client_connections`:

   | column | meaning |
   |---|---|
   | `id` | 22-char public id, as `HANDLE_BYTES` |
   | `user_id` | owner, `ON DELETE CASCADE` |
   | `kind` | `desktop` or `extension` |
   | `name` | at most 64 characters, user-renamable |
   | `client_key` | `installId` for extension, random `device_id` for Desktop; unique with `(user_id, kind)` |
   | `grant_digest`, `grant_prev_digest` | sha256 of the current and previous grant; Desktop only; null when revoked |
   | `created_at`, `last_used_at` | times |
   | `grant_expires_at` | sliding expiry of the grant |
   | `revoked_at` | null while active |

   Live sessions stay in `VaultSessions`; `_Session` carries `connection_id`, replacing the `client.startswith("desktop:")` string. The list state is derived: **Active** (a live session exists), **Password needed** (record valid, no live session), **Revoked**. Revoked records are kept 30 days, then deleted.
3. **Desktop approval creates the connection, not a session.** `POST /api/desktop/connections` (no auth, rate limited) gains `device_name`, `platform`, `device_id` and a PKCE `challenge`, and returns the request, secret, a four-digit match code and the verification URL. The approval page (signed-in, unlocked web client) shows device name, platform and the match code and offers Approve / Decline. Approve creates (or, for a known `device_id`, re-binds) the record and a grant. `poll` hands `connection_id` and `grant` once, bound to the PKCE verifier. The one-shot, hash-only, atomic-claim handling of the request stays.
4. **Launch with a grant.** Desktop calls `POST /api/desktop/connections/ticket` with the grant; the server verifies it against the record, checks `revoked_at` and expiry, updates `last_used_at` and returns a one-time ticket valid 60 s. The server window opens on the regular sign-in form (username and master password, the multi-user `POST /auth/login` flow of the web client) carrying the ticket. The ticket only hands the connection to the window: on load the window trades it at `POST /api/desktop/connections/window` for a window key held in that window's `sessionStorage` (never the grant, never in native code). The key opens nothing by itself, lives until the connection is revoked, the user is revoked or the server restarts, and each new window replaces the connection's previous key. The login request carries the window key as an extra field and may be repeated after a wrong password, a lock or an idle end; the server opens the FULL session as usual and binds it to `connection_id`. An unknown key (revoked connection, restarted server) is answered `401 revoked`, never as a wrong password and never as an unbound sign-in. There is no separate Desktop login endpoint. The submitted username must be the connection's owner, otherwise the generic invalid-login answer is returned without revealing whose grant it is. Lock, idle end and 12 h end return the window to the password form; they do not forget the connection. "Disconnect" closes the window and locks without revoking. "Forget server" revokes the grant and wipes the credential-store entry.
5. **Grant storage.** OS credential store only (service `nedra-desktop`, account = origin). `server-choice.json` stays secret-free and holds exactly `origin`, `selected`, `device_id`. Where no credential store exists (Linux without Secret Service) the grant is not saved and Desktop uses the full approval on each launch, saying so. No file fallback.
6. **Revocation.** `DELETE /api/connections/{id}` in one transaction sets `revoked_at`, nulls both digests, then removes every live session with that `connection_id`. A revoked grant gets `401 revoked`; Desktop wipes its credential-store entry and shows link entry, not an error. `DELETE /api/connections` revokes all but the connection owning the caller's session. Unknown id or another user's id: 404.
7. **Extension uses the same record.** `login_extension` and the extension handoff upsert `(user, extension, installId)` and stamp sessions with `connection_id`. No grant, no new extension storage (a browser has no safe place for it). Revoke kills its live session at once. Revoke also blocks new unlocks from that `installId` (D5).
8. **Server URL change.** The connection key on the client is the origin. A different origin is a new connection and a new approval. The client never follows a redirect and never sends the grant to another origin. "Change server" drops the grant for the old origin. The old record stays in the web list until revoked. If the same server moves with its database, a new approval with the stored `device_id` re-binds the existing record instead of adding a duplicate.
9. **One endpoint family, no aliases.** The Connections screen and `/api/connections*` replace `GET/DELETE /extension/sessions…`, the Desktop revoke button on the approval page and `DELETE /desktop/connections/{handle}`. They are deleted in the same change together with their callers. Desktop and server ship together; an old Desktop gets a clear "update required" instead of a second code path.
10. **No migration of existing pairings.** Pairings and approvals exist only in memory and end with the restart that deploys the change. Extensions re-unlock once and a record appears; Desktops are approved once.

Endpoint summary: `POST /api/desktop/connections` (start), `GET /api/desktop/connections/{request}` (what the page confirms), `POST …/answer`, `POST …/poll`, `POST …/ticket`, `POST …/window`; `GET /api/connections`, `PATCH /api/connections/{id}`, `DELETE /api/connections/{id}`, `DELETE /api/connections`. Rate limits follow the current `desktop.py` ones.

## Decisions by Nikita

- **D1. Sign-in on Desktop.** Username and master password are entered in the Desktop window, as in the web client. Variant C (joining an open vault without a password) is not built and not specified.
- **D2. Schema number.** `client_connections` joins schema 11 with the hardware-factor removal: one operator conversion, whose `docs/UPDATING.md` step gets the `CREATE TABLE`. Implementation starts after the removal PRs merge and before release 6.0.0.
- **D3. Grant lifetime.** Sliding 90 days, no absolute cap.
- **D4. Password change and reset.** A user's own password change keeps connections; administrator reset and user deactivation revoke them.
- **D5. Extension revoke.** Revoke ends the live session and blocks new unlocks from that `installId` (`revoked_at` is checked in `login_extension` and on redeem).
- **D6. Credential store dependency.** The `keyring` crate is allowed. Without a credential store (Linux without Secret Service) the grant is not saved and Desktop says that approval is needed on every launch.
- **D7. Grant rotation.** The grant rotates on every ticket; the previous grant is accepted once to survive a lost response; any other reuse revokes the connection.

## Risks

- Desktop becomes stricter than today (password in Desktop at each unlock); said in the user-facing text and release notes.
- The schema change needs the removal change merged first and ships in the same release (6.0.0).
- `server.rs`, `DesktopGate.jsx` and `vault_sessions.py` are hotspots for several cards; work is split by layer (backend → frontend → desktop), not by feature.
- Backup and restore with the new table are unverified; task 1.6 proves them.
