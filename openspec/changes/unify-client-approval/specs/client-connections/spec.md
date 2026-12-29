## REMOVED Requirements

### Requirement: Extension uses the same connection model

**Reason**: A password sign-in no longer creates a connection; approval on the site does.
**Migration**: Connect the extension once more and choose Allow on the site.

## ADDED Requirements

### Requirement: Extension connects by approval on the site

A connection of kind `extension`, identified by its `installId`, SHALL be created only when a signed-in user allows the browser on the web client's approval screen, the same screen Desktop uses.

#### Scenario: Connect

- **WHEN** the user enters the address in the extension and chooses Connect
- **THEN** the web client opens on the approval screen, after sign-in if needed, and Allow creates the connection, unlocks the extension, closes the tab and returns to the extension settings

#### Scenario: Deny, close or expiry

- **WHEN** the user chooses Deny, closes the tab, cancels in the extension or does not answer within 5 minutes
- **THEN** no connection is created and the extension offers Connect again

#### Scenario: Password without approval

- **WHEN** a browser that was never allowed sends the correct username and master password
- **THEN** the server answers `revoked`, opens no session and creates no connection

### Requirement: Extension sessions follow the connection

Every extension session SHALL carry its connection id. The username and master password SHALL unlock only an extension whose connection is not revoked. The extension SHALL NOT receive a grant and SHALL keep its token in memory-only browser storage.

#### Scenario: Repeated unlock

- **WHEN** the same `installId` unlocks again
- **THEN** the same record is used, its last-used time is updated and no duplicate is created

#### Scenario: Revoke ends the live session

- **WHEN** the user revokes an extension connection
- **THEN** the extension's open session stops working at once

#### Scenario: Browser restart

- **WHEN** the browser restarts
- **THEN** the record stays, its state is Password needed, and no grant is required or stored

#### Scenario: Unlock after revoke

- **WHEN** a revoked extension sends the correct username and master password
- **THEN** no session opens and the extension offers Connect; allowing it again replaces the revoked record with a new one
