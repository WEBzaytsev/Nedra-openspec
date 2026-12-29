# One approval for Desktop and the extension

## Why

Desktop asks for permission on the site. The extension accepted the username and master password at once, offered a second way through the site on a bare unstyled page, and reported "Connected" next to "Locked" with no next step. The owner asked for one flow.

## What Changes

- Connect in the extension opens the site; Allow there connects and unlocks it.
- Desktop and the extension share one approval screen.
- The server refuses a password sign-in from a browser that was not allowed or was revoked.
- The extension settings show one state with one next step.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `client-connections`: how an extension gets its connection and what revoking it means.

## Impact

`backend`, `frontend`, `extension`. No schema change. Release 6.2.0. The new extension needs a 6.2.0 server and one new approval.
