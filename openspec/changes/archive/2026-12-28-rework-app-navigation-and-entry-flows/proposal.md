# Proposal: rework navigation and entry flows

## Why

The owner rejected the interface as unusable: too many popups, muddled sections, paths that end nowhere, and password management that gets in the way. A walk through every screen of 6.0.0 (web, 1440 px and 390 px) and its source confirmed the causes:

- Every task opens a dialog over the list: folders, trash, password check, backup, import, groups, folder access, sharing, history, entry form, settings, connections. Some open a second dialog on top.
- The sidebar holds 11 equal items that mix places (vault, trash), one-off operations (backup, import) and account settings (change password, recovery code). "Folders" opens access management instead of showing a folder's entries.
- Every list row carries up to seven icon buttons and a permanent checkbox.
- Editing hides the entry it edits, the entry name cannot be changed although the server supports it, and the open entry is not in the address on desktop, so Back and reload lose it.
- Moving one entry to the trash asks for confirmation although it is reversible, while the undo exists only for bulk operations.
- A finding of the password check leads to a form in another dialog and back to the start of the list.

## What Changes

- One workspace with stable places: all entries, favorites, password check, trash and each folder in the sidebar; users and settings below.
- List on the left, entry on the right. Viewing, creating, editing, access and password history happen in the entry pane; the pane is part of the address.
- Folders are places. Rename, access, journal and deletion are on the folder's own settings page.
- Settings are one page with sections: security, connections, import and backup, appearance, auto-lock (administrator), browser extension (Desktop), updates.
- Users and groups are pages with their own addresses.
- Reversible actions run at once and offer Undo. Dialogs remain only for actions that cannot be undone and for the Desktop pairing request.
- The entry name can be edited.
- **BREAKING** (interface addresses only): `/passwords?tool=…`, `/entries/new`, `/account/*`, `/updates` are removed without redirects.

## Capabilities

### New Capabilities

- `app-interface`: places, navigation, entry pane, folder, settings and user pages, feedback and confirmation rules of the web and Desktop client.

### Modified Capabilities

None.

## Impact

- `frontend/src`: shell, routes, vault, access, users and settings components; RU and EN strings.
- No change to the API, storage, cryptography, session handling, extension or Desktop shell. Native menu action ids stay.
- Sign-in, Desktop connection and vault selection screens are out of scope.
