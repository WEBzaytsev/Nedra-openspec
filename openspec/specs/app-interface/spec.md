# app-interface Specification

## Purpose

Defines how the web and Desktop interface is organized: places and their addresses, working with entries beside the list, undo and confirmation, and settings, so that every task has a way forward and back.

## Requirements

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

### Requirement: Navigation holds places only

The sidebar SHALL list all entries, favorites, password check, trash, the user's folders, users (administrators only) and settings. One-off operations and account settings SHALL NOT be sidebar items.

#### Scenario: Open a folder

- **WHEN** the user selects a folder in the sidebar
- **THEN** its entries are listed

#### Scenario: Create a folder

- **WHEN** the user adds a folder in the sidebar and enters a name
- **THEN** the folder is created and opened without a dialog

#### Scenario: Narrow screen

- **WHEN** the screen is narrower than 980 px
- **THEN** the same items are available from the menu button

### Requirement: Entries are managed beside the list

Viewing, creating, editing, access management and password history SHALL happen in the entry pane next to the list, or in its place on narrow screens, without dialogs.

#### Scenario: Copy from the list

- **WHEN** the user presses the copy button of a row
- **THEN** the password is copied without opening the entry

#### Scenario: Edit

- **WHEN** the user edits an entry and saves
- **THEN** the pane shows the updated entry and the list keeps its position

#### Scenario: Rename

- **WHEN** the user changes the entry name and saves
- **THEN** the entry has the new name and keeps its access, history and attachments

#### Scenario: Leave with unsaved changes

- **WHEN** the user leaves the edit form with unsaved changes and opens the entry again in the same session
- **THEN** the entry offers to continue editing or discard the changes

#### Scenario: Add several entries

- **WHEN** the user creates an entry
- **THEN** the created entry is opened and the add button stays available

#### Scenario: Read-only access

- **WHEN** the user has read access only
- **THEN** no editing, access or deletion action is offered

### Requirement: Reversible actions do not ask

Moving entries to the trash or to another folder SHALL run at once and offer Undo. Reusing an earlier password SHALL run at once and keep the replaced one in the history. A dialog SHALL be shown only before an action that cannot be undone.

#### Scenario: Trash with undo

- **WHEN** the user moves an entry to the trash and presses Undo
- **THEN** the entry is back in its place

#### Scenario: Permanent deletion

- **WHEN** the user deletes an entry permanently
- **THEN** a confirmation names the entry and says that this cannot be undone

### Requirement: No dead ends

Every empty, failed or finished state SHALL offer the next step.

#### Scenario: Empty vault

- **WHEN** the vault has no entries
- **THEN** adding an entry and importing are offered

#### Scenario: Nothing found in a folder

- **WHEN** a search in a folder or favorites finds nothing
- **THEN** searching all entries with the same text is offered

#### Scenario: Password check finding

- **WHEN** the user opens a flagged entry
- **THEN** the pane says what is wrong, names the entries that share the password and offers to change it, and the check list stays in place

#### Scenario: Folder with entries cannot be deleted

- **WHEN** a folder still has entries
- **THEN** its settings say that it must be emptied first and lead to its entries

### Requirement: Folder settings

A folder SHALL have a settings page with its name, access of users and groups, journal and deletion, available to those who may manage it.

#### Scenario: Grant access

- **WHEN** the owner chooses a user or group and a permission
- **THEN** access is granted and shown in the list on the same page

#### Scenario: Entry inherits access

- **WHEN** an entry is in a folder that others can access
- **THEN** the entry's access view says that the folder also grants access and leads to its settings

### Requirement: Settings in one place

Password and recovery code, connections, import and backup, language and theme, auto-lock, the Desktop browser extension and updates SHALL be sections of one settings page. Auto-lock SHALL be available to administrators only.

#### Scenario: Import finishes

- **WHEN** an import completes
- **THEN** the result is shown on the page with a link to the entries

### Requirement: Users and groups are pages

Each user and group SHALL have a page with its properties and actions.

#### Scenario: Manage a user

- **WHEN** an administrator opens a user
- **THEN** role, status, folder access, sessions, password reset and deletion are on that page

#### Scenario: Service token

- **WHEN** a service token is issued
- **THEN** it is shown once on the user's page with a copy button

### Requirement: Usable on a phone and from the keyboard

At 390 px every action SHALL be reachable without horizontal scrolling, with Back and the main action at the bottom. The list, the row actions and the pane SHALL be operable from the keyboard with a visible focus.

#### Scenario: Phone

- **WHEN** an entry is open at 390 px
- **THEN** it takes the whole screen and Back at the bottom returns to the list
