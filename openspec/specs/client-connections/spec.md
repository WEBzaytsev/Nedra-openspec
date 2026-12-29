# client-connections Specification

## Purpose

Defines how Desktop apps and browser extensions stay connected to a server across restarts, how they sign in, and how a user sees and revokes them.

## Requirements

### Requirement: Connections are persistent records

The server SHALL keep one persistent record per connected Desktop or browser extension, owned by one user, with a name, kind (`desktop` or `extension`), creation time, last-used time and revocation state. Records SHALL survive a restart of the server and of the client. Live sessions SHALL remain in server memory only.

#### Scenario: Record survives a server restart

- **WHEN** a connection exists and the server restarts
- **THEN** the connection is still listed for its owner and has no live session

#### Scenario: One user cannot see another user's connections

- **WHEN** a user lists or revokes connections
- **THEN** only that user's own records are returned or affected

### Requirement: First-time Desktop connection by instance link

A Desktop that has no connection for an instance SHALL ask for the instance link, start an approval, and become connected only after a signed-in, unlocked web client approves it. The approval page SHALL show the device name, platform and a match code that Desktop shows too.

#### Scenario: Approve

- **WHEN** the user enters the instance link in Desktop and approves the request in the web client after comparing the match codes
- **THEN** a connection of kind `desktop` is created, Desktop stores its grant in the OS credential store, and the server window opens on the sign-in form (username and master password)

#### Scenario: Decline or expiry

- **WHEN** the user declines the request or it expires unanswered
- **THEN** no connection is created and Desktop returns to link entry

#### Scenario: Approval does not unlock

- **WHEN** a request is approved
- **THEN** no vault session is opened for Desktop until the username and master password are entered in the Desktop window

#### Scenario: Approval needs an unlocked web client

- **WHEN** the web client holding the approval page has no open vault session
- **THEN** the request cannot be approved

#### Scenario: Grant never reaches files

- **WHEN** a connection is approved
- **THEN** the grant is written only to the OS credential store, and `server-choice.json` contains `origin`, `selected` and `device_id` only

### Requirement: Later launches reconnect without link or button

A Desktop that holds a valid grant for the saved origin SHALL, on launch, reconnect without asking for the link, without a browser approval and without the Connect button, and SHALL open the server window on the master-password form.

#### Scenario: Launch after close

- **WHEN** the user closed the app earlier and starts it again
- **THEN** the server window opens on the sign-in form (username and master password) and the connection's last-used time is updated

#### Scenario: Launch after lock or idle end

- **WHEN** the vault was locked, idled out or reached the session ceiling
- **THEN** the window shows the sign-in form and the connection is not forgotten

#### Scenario: Disconnect

- **WHEN** the user chooses Disconnect or closes the server window
- **THEN** the window closes and the session is locked, the grant stays valid and the next launch reconnects as above

#### Scenario: Forget server

- **WHEN** the user chooses Forget server
- **THEN** the connection is revoked on the server, the credential-store entry is removed and Desktop shows link entry

#### Scenario: Server restarted meanwhile

- **WHEN** the server restarted since the last launch
- **THEN** the grant still works and the user signs in with username and master password

#### Scenario: No credential store

- **WHEN** the platform offers no credential store
- **THEN** no grant is saved, the user is told that the connection will not be remembered, and each launch runs the full approval

#### Scenario: Switch to the local vault

- **WHEN** a user with a saved server chooses the local vault
- **THEN** later launches open the local vault, and the server screen still offers the last address and Forget server

### Requirement: Master password remains the only unlock

No grant, ticket, connection record or approval SHALL open a vault session by itself. A session SHALL be opened only by the master password (or by the existing recovery flows). A ticket SHALL be single-use and valid for 60 seconds; the Desktop window SHALL trade it on load for a window key that binds every sign-in of that window to the connection for as long as the window stays open.

#### Scenario: Grant without password

- **WHEN** a client presents a valid grant and no master password
- **THEN** it receives a ticket at most, and no session or vault data

#### Scenario: Ticket replay

- **WHEN** a ticket is used twice or after 60 seconds
- **THEN** the second or late use is refused

#### Scenario: Wrong password with a valid ticket

- **WHEN** the master password is wrong
- **THEN** the generic invalid-login response is returned and no session opens

#### Scenario: Password change or recovery in the Desktop window

- **WHEN** the user changes the password or signs in with a recovery code in the Desktop window
- **THEN** the new session is bound to the same connection and ends when the connection is revoked

#### Scenario: Sign-in long after the window opened

- **WHEN** the sign-in form has been open for more than 60 seconds, or the password was wrong before, and then the correct password is entered
- **THEN** a FULL session is opened bound to the connection

#### Scenario: Sign-in after lock

- **WHEN** the vault was locked or idled out and the user signs in again in the same window
- **THEN** the new session is bound to the same connection and revoking it ends that session

#### Scenario: Window key no longer valid

- **WHEN** a sign-in carries a window key the server does not know (connection revoked, server restarted)
- **THEN** the server answers `revoked`, no session opens and the window asks to be reopened

#### Scenario: Unlock binds the session

- **WHEN** the master password is correct
- **THEN** a FULL session is opened bound to that connection and its last-used time is updated

#### Scenario: Ticket with another user's name

- **WHEN** a sign-in carries a valid window key but a username that is not the connection's owner
- **THEN** it is refused with the same answer as a wrong password and no session is opened

### Requirement: Connections screen in the web client

A signed-in user SHALL have one Connections screen, reachable in the browser and in the Desktop server window, that lists the user's Desktop and extension connections with name, kind, created, last used and state (Active, Password needed, Revoked), marks the connection of the current window, and offers rename, revoke and revoke-all-others.

#### Scenario: List

- **WHEN** a user opens the screen with one Desktop and one extension connection
- **THEN** both are shown with name, kind, created, last used and state

#### Scenario: Active and password-needed

- **WHEN** a connection has a live session
- **THEN** its state is Active; with a valid record and no live session it is Password needed

#### Scenario: Rename

- **WHEN** the user renames a connection to a name of at most 64 characters
- **THEN** the new name is shown on every client; a longer or empty name is refused

#### Scenario: Empty state

- **WHEN** the user has no connections
- **THEN** one sentence explains how to connect Desktop and the extension

#### Scenario: Revoke all others

- **WHEN** the user chooses revoke-all-others
- **THEN** every connection except the one owning the current session is revoked

### Requirement: Revocation takes effect immediately

Revoking a connection SHALL, in one step, mark it revoked, make its grant unusable and end every live session bound to it. A revoked connection SHALL stay listed as Revoked for a retention period, then be removed.

#### Scenario: Live Desktop session

- **WHEN** a connection with an open session is revoked
- **THEN** the very next request with that session's token is refused

#### Scenario: Grant after revoke

- **WHEN** Desktop presents the grant of a revoked connection
- **THEN** the server answers `revoked`, Desktop removes its credential-store entry and shows link entry without an error banner
- **AND** later launches show link entry and open the browser only after the user connects

#### Scenario: Unknown or foreign id

- **WHEN** the id does not exist or belongs to another user
- **THEN** the server answers not found, not success

#### Scenario: Reconnect after revoke

- **WHEN** a revoked Desktop is approved again
- **THEN** a fresh connection record is created and works normally

### Requirement: Extension uses the same connection model

A browser extension SHALL appear on the Connections screen as a connection of kind `extension`, identified by its `installId`. The record SHALL be created at the first unlock or handoff and every extension session SHALL carry its connection id. The extension SHALL NOT receive a grant and SHALL keep its current token storage.

#### Scenario: First unlock creates the record

- **WHEN** an extension unlocks with the master password for the first time
- **THEN** a connection of kind `extension` appears with the browser name and the unlock time

#### Scenario: Repeated unlock

- **WHEN** the same `installId` unlocks again
- **THEN** the same record is used, its last-used time is updated and no duplicate is created

#### Scenario: Revoke ends the live session

- **WHEN** the user revokes an extension connection
- **THEN** the extension's open session stops working at once and the extension asks for the password again

#### Scenario: Browser restart

- **WHEN** the browser restarts
- **THEN** the record stays, its state is Password needed, and no grant is required or stored

#### Scenario: Unlock after revoke

- **WHEN** a revoked extension unlocks with the correct username and master password
- **THEN** a fresh connection record replaces the revoked one and works normally

### Requirement: Server URL change

A connection SHALL belong to one origin. Desktop SHALL send its grant only to the exact saved origin over HTTPS and SHALL NOT follow redirects with it.

#### Scenario: New address

- **WHEN** the user enters a different instance link
- **THEN** a new approval starts, and the grant for the previous origin is removed when the user chooses Change server

#### Scenario: Old address unreachable

- **WHEN** the saved origin no longer answers
- **THEN** Desktop shows that the server address has changed and asks for the new one, with the old link prefilled, and the grant is sent nowhere else

#### Scenario: Redirect

- **WHEN** the saved origin redirects to another host
- **THEN** the grant is not sent to that host

#### Scenario: Same server at a new address

- **WHEN** the server moved with its database and the user approves from the new address
- **THEN** the existing record for the Desktop's `device_id` is re-bound with a new grant and the list shows one connection

#### Scenario: Old record

- **WHEN** a connection for an abandoned address remains
- **THEN** it stays listed until the user revokes it

### Requirement: Superseded paths are removed

The server SHALL NOT keep the Desktop approval that copies an open web session, the `GET/DELETE /extension/sessions…` endpoints, the Desktop revoke by handle, or the `desktop:<request>` session label. Clients SHALL NOT call them.

#### Scenario: Old endpoints

- **WHEN** a client calls a removed endpoint
- **THEN** the server answers as for an unknown route

#### Scenario: Existing pairings at deploy

- **WHEN** the server with this change starts after an older one
- **THEN** earlier in-memory extension pairings and Desktop approvals are gone, and each client reconnects through the new flow without any migration code
