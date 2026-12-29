# Design

## Decisions

- **Two requests, not one.** The server creates an entry and grants access separately. A refused grant does not undo the entry; the message names the people.
- **Chosen people live in the form**, so the encrypted draft keeps them.
- **The side block wraps below** when the pane is too narrow, so no extra breakpoint is needed.
- **Phones keep separate views** for access and history: there is no room beside the entry.
