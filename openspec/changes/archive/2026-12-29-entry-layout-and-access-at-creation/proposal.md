# Entry layout and access at creation

## Why

The owner found that half of a wide screen stayed empty with nothing selected and beside an open entry, that access could not be set while creating an entry, and that entry data was one long unsorted column.

## What Changes

- The list takes the whole width until an entry is opened.
- The entry pane shows sign-in data and, beside it, one block with folder, access, tags and history.
- Access management and password history open in that block.
- Access is chosen in the form for a new entry.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `app-interface`: entry layout, list columns, access at creation.

## Impact

`frontend` only. The API stays the same: access is granted with the existing share requests after the entry exists. Release 6.1.0 together with `finish-6-0-gaps`.
