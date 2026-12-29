# Design

## Decisions

- **Revoke is not a ban.** The extension id is chosen by the client, so refusing it only stopped the owner; a reinstall got around it. Revoke ends sessions. Keeping out someone who knows the password needs a password change, and the documentation says so.
- **Return address is an allowlist** of the first path segment. Only same-origin application paths pass.
- **`previous_origin` in `server-choice.json`** is separate from `origin`, so the meaning of `origin` plus `selected` and files written by 6.0.0 stay valid.
- **Backup password check** runs the same export into the null device. It adds no API for guessing a password and doubles only the export time of a local vault.
