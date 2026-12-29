# Finish 6.0 gaps

## Why

Release 6.0.0 left a few dead ends: signing in after a lock lost the open folder or settings section, a revoked browser extension was refused for 30 days, and choosing the local vault in Desktop left a server connection that could no longer be forgotten from the app. The Desktop backup asked for a file before it reported a wrong password.

## What Changes

- Sign-in returns to any place of the interface, not only to all entries and users.
- A revoked extension reconnects with username and master password and gets a fresh record, as Desktop does.
- Desktop remembers the last server while the local vault is selected.
- Desktop checks the backup password before the save window; closing that window is not an error.
- Desktop windows fit the screen, and a fresh start does not claim that a server window was closed.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `app-interface`: return after lock, Desktop backup order.
- `client-connections`: extension after revoke, last server with the local vault.

## Impact

`backend/crud/connections.py`, `desktop/core/desktop_core/native_files.py`, `desktop/src-tauri`, `frontend/src/platform`, extension messages, docs. No schema change. Release 6.1.0.
