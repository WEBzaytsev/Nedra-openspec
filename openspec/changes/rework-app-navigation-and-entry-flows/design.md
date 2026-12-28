# Design

## Context

React 19, Gravity UI v8, easy-peasy store, react-router 7 with `BrowserRouter`. The same bundle runs in the browser, in the Desktop local vault and in the Desktop server window. The server already supports rename through `PATCH /passwords/update`, undo through `/vault/entries/trash/undo` and `/vault/entries/move/undo`.

## Goals / Non-Goals

**Goals:** every place has an address; every screen has a way back and a next step; the frequent path (find → copy) takes one action from the list; no dialog over a dialog.

**Non-Goals:** API changes, new password features, a new visual language, sign-in screens.

## Decisions

1. **Addresses.** `/passwords`, `/favorites`, `/folders/:id`, `/check`, `/trash`; `/folders/:id/settings`; `/settings/:section`; `/users`, `/users/new`, `/users/:id`, `/groups`, `/groups/:id`. The entry pane is `?entry=<id|new>` plus `view=edit|access|history`, so it works in every place and Back closes it. Search text is not put into the address: it may contain names from the vault and would stay in browser history.
2. **Layout.** From 768 px: list and pane side by side, each with its own scroll. From 1080 px: permanent sidebar. Below 768 px: one column, the pane replaces the list, and Back and the main action sit in a bottom dock. One hook (`useShell`) answers which layout is active.
3. **Row.** Icon, name, account, two actions: copy password and "more". The rest is in the "more" menu, which is also the context menu. Checkboxes appear only in selection mode.
4. **Form.** Name, account, password, site, folder are always visible. Two-factor key, note, tags and custom fields are equal buttons that add a field; filled ones are shown open. There is no common "advanced" group. Attachments are managed in the entry view because they are saved separately from the form.
5. **Unsaved edits.** Leaving the edit form keeps the changes in memory for the session and the entry offers to continue or discard them. This replaces a "discard changes?" dialog. A new entry keeps its existing encrypted draft.
6. **Undo instead of confirmation.** Trash and move run at once with an Undo toast, for one entry and for many, through the bulk endpoints that return receipts. Reusing an old password needs no confirmation: the server puts the current one into the history and the history length does not change.
7. **Confirmation stays** for: permanent deletion, deleting a user, folder or group, removing unreadable items, revoking connections, removing an attachment.
8. **Password check is a place.** It lists flagged entries with the reason; the entry opens beside it, says what is wrong and offers to change the password. The 0–100 score is removed: it did not say what to do.
9. **Access is one component** for an entry, a folder and a user's folders: who, permission, expiry, revoke. A change of permission is saved at once.
10. **Old addresses are removed** without redirects; there are no external users.

## Risks / Trade-offs

- Large replacement of screens → every place is walked through in a real browser against a real server at 1440, 1024 and 390 px, light and dark.
- Undo toast can be missed → the entry stays in the trash and can be restored there.
- Edits kept in memory are lost on lock, as today → the edit form is the only place affected; new entries keep the encrypted draft.

## Migration Plan

Frontend only, ships in 6.0.0. Rollback is the previous frontend image.
