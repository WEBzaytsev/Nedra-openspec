## MODIFIED Requirements

### Requirement: Entries are managed beside the list

Viewing, creating, editing, access management and password history SHALL happen in the entry pane next to the list, or in its place on narrow screens, without dialogs. On screens wide enough for a list and a pane, access management and password history SHALL open beside the entry data and SHALL NOT replace it.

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

#### Scenario: Manage access on a wide screen

- **WHEN** the owner opens access management or password history of an open entry
- **THEN** it takes the place of the folder and access block, the sign-in data stays visible, and closing it returns to the entry

## ADDED Requirements

### Requirement: Screen width shows entry data

With no entry open, the list SHALL take the whole width and show login, site, folder and date of change; the password check SHALL also show the issue. An open entry SHALL use the pane width for its data and SHALL show its folder, access, tags and date of change as one block.

#### Scenario: Nothing selected

- **WHEN** no entry is open on a wide screen
- **THEN** no empty pane is shown and the list takes its place

#### Scenario: Open and close an entry

- **WHEN** the user opens an entry from the wide list and closes it again
- **THEN** its row stays in view both times

#### Scenario: Who can see the entry

- **WHEN** the owner opens an entry
- **THEN** the entry names the users with direct access and, if the owner manages the folder, everyone who has access through it

### Requirement: Access at creation

The form for a new entry SHALL let the user choose who gets access and with which permission and expiry, and SHALL show who gets access through the chosen folder. Access SHALL be granted right after the entry is created.

#### Scenario: Create and share

- **WHEN** the user picks people in the form and creates the entry
- **THEN** the created entry opens and lists their access

#### Scenario: Draft

- **WHEN** the page is reloaded before the entry is created
- **THEN** the chosen people are restored with the draft

#### Scenario: Access could not be granted

- **WHEN** the entry is created but access for someone is refused
- **THEN** the entry is kept, and a message names the people who did not get access
