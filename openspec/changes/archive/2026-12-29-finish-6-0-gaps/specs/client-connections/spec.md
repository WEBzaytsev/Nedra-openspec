## MODIFIED Requirements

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
