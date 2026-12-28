## MODIFIED Requirements

### Requirement: Places have addresses

Every place and every open entry SHALL have its own address. Browser Back SHALL return to the previous place, and reloading SHALL reopen the same one after sign-in. Search text SHALL NOT be written to the address.

#### Scenario: Open entry and go back

- **WHEN** the user opens an entry from a folder and presses Back
- **THEN** the entry closes and the same folder is shown with its search and scroll position

#### Scenario: Reload

- **WHEN** the user reloads the page with an open entry
- **THEN** the same place and the same entry are shown

#### Scenario: Entry is gone

- **WHEN** the address names an entry that does not exist or is not accessible
- **THEN** the pane says so and offers to return to the list

#### Scenario: Lock and sign in again

- **WHEN** the vault locks while a folder, favorites, password check, trash, a user, a group or a settings section is open and the user signs in again
- **THEN** the same place is shown

### Requirement: Settings in one place

Password and recovery code, connections, import and backup, language and theme, auto-lock, the Desktop browser extension and updates SHALL be sections of one settings page. Auto-lock SHALL be available to administrators only.

#### Scenario: Import finishes

- **WHEN** an import completes
- **THEN** the result is shown on the page with a link to the entries

#### Scenario: Wrong password for a Desktop backup

- **WHEN** the user enters a wrong master password for a backup in the local Desktop vault
- **THEN** the error is shown before the save window opens

#### Scenario: Backup save window closed

- **WHEN** the user closes the save window without choosing a file
- **THEN** no file is created, no error is shown and the entered password stays in the form
