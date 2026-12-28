# Proposal

## Why

Nedra Desktop in server mode asks for the instance link and a "Connect" press on nearly every launch. The only thing it stores is `{origin, selected}`; `selected` is cleared by closing the window, by every lock and by "Disconnect", and even with `selected` set each launch runs a new browser approval that copies an open web session. The session token lives in memory only, so nothing survives a restart of the client or the server.

The web client cannot answer "which devices are connected to my vault": the browser extension is listed only while its in-memory session lives, Desktop is not listed at all, and the one Desktop revoke button exists on the approval page while that page stays open. The server has no persistent record of any client.

Users need to connect a client once, have it come back on later launches without retyping the link, and see and cut off every connected client from one screen.

## What Changes

- Add a persistent record per connected client (`desktop` or `extension`) with name, kind, created, last used and revoked state, owned by one user.
- **BREAKING** Desktop approval no longer copies an open web session. Approving in the web client creates a connection and gives Desktop a long-lived grant. The grant is stored only in the OS credential store.
- On later launches Desktop presents the grant, skips link entry, approval and the Connect button, and opens the server window on the master-password form. The master password remains the only way to unlock the vault: a grant never opens a vault by itself.
- The web client gets one "Connections" screen that lists Desktop and extension connections and offers rename, revoke and revoke-all-others. It replaces the extension-only list and the Desktop revoke button on the approval page.
- Revoking a connection ends its live sessions at once; for Desktop the grant stops working and the client returns to link entry.
- The extension joins the same model: a connection record is created at its first unlock and its sessions carry the connection id. It receives no grant.
- A different server URL is a different connection; the grant for the old URL is dropped when the user changes server.
- Remove the superseded paths in the same change: the Desktop approval that opens a FULL session, `GET/DELETE /extension/sessions…`, the `desktop:<request>` client string and the Desktop-only revoke on the approval page. Existing extension pairings and Desktop approvals are in memory only, so nothing is migrated: they end at the server restart that deploys this change and are re-created on next use.
- SQLite schema gains one table, `client_connections` in schema 11, together with the hardware-factor removal (see design D2).

Not changed: master-password login, recovery codes, administrator reset, forced temporary-password change, ACLs, MCP service accounts, backup format, the local (non-server) Desktop mode and its extension binding, the extension's session token storage.

## Capabilities

### New Capabilities

- `client-connections`: persistent Desktop and extension connections, reconnect without re-entering the link, the Connections screen, revocation, behaviour on server URL change, and the rule that unlocking stays with the master password.

### Modified Capabilities

(none — the store has no canonical specs yet; `account-authentication` is still an unarchived change)

## Impact

- Backend: `models.py`, `storage.py` (schema), `vault_sessions.py`, `api/endpoints/{desktop,extension}.py`, new `api/endpoints/connections.py` and `crud/connections.py`, `crud/auth.py` (`login_extension`), `schemas.py`, `routes.py`, rate limits, tests, `docs/UPDATING.md`.
- Frontend: `DesktopConnectPage`, `DesktopSessionPage`, `LoginPage`, `SettingsModal`, `TopMenu`, `platform/DesktopGate`, `serverMode`, RU/EN locales.
- Desktop (Tauri): `server.rs`, `lock.rs`, `lib.rs`, `Cargo.toml`, `capabilities/default.json`.
- Extension: displays the connection state it already gets back; no storage change.
- Docs: `docs/EXTENSION.md`, `docs/UPDATING.md`, `docs/VAULT_FORMAT.md`, `README.md`, `desktop/README.md`.
- Ordering: overlaps the three removal branches of `remove-hardware-factors-and-device-unlock` (`storage.py`, `docs/UPDATING.md`, `lib.rs`, `lock.rs`, `capabilities/default.json`, `LoginPage.jsx`, `TopMenu.jsx`). Implementation starts after they merge.
