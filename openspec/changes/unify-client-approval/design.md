# Design

## Decisions

- **Allow unlocks the extension.** Desktop asks for the password in its own window after approval; the extension has none, and the user has just signed in on the site. Its session is limited to filling.
- **No match code for the extension.** It opens the tab itself and accepts the answer only from that tab. Desktop crosses from one program to another and keeps the code.
- **The request stays in the address fragment**, so it does not reach server logs, and survives sign-in.
- **The server decides.** The extension remembers that it was allowed only to choose the screen.
