# account-authentication Specification

## Purpose

Defines how people and service accounts prove who they are and open a vault, and which unlock methods do not exist.

## Requirements

### Requirement: Master password is the only human unlock method

A human account SHALL authenticate to the vault with its username and master password only. No hardware security key, device-bound key, Touch ID or Secure Enclave credential SHALL be accepted, enrolled, offered or required at login, at unlock, or to authorize any sensitive action.

#### Scenario: Login with username and password

- **WHEN** an active human account submits its correct username and password
- **THEN** a session is opened and no second challenge is returned or required

#### Scenario: Wrong password

- **WHEN** a login request carries a wrong password
- **THEN** the request is refused with the generic invalid-login response and nothing indicates that another unlock method exists

#### Scenario: Sensitive action with a valid session

- **WHEN** an authorized caller performs a sensitive action (user disable, reset, token rotation, backup export, password change)
- **THEN** the action runs under its existing authorization and the request carries no assertion field

### Requirement: No hardware-factor or device-unlock interface

The server SHALL NOT expose any endpoint, request field, response field, feature flag, configuration setting or error code for hardware security keys or device unlock, and the clients (web, desktop, extension, CLI) SHALL NOT present any control, text or flow for them.

#### Scenario: Removed endpoints

- **WHEN** a client requests any path under `/security` or any device-unlock login path
- **THEN** the server answers as for an unknown route

#### Scenario: Metadata

- **WHEN** a client reads the server metadata
- **THEN** the feature list contains neither a security-factor nor a device-unlock entry

#### Scenario: Account security screens

- **WHEN** a signed-in user opens account security in the web or desktop app
- **THEN** only the controls that remain (password change, recovery code, session and connection management) are shown, and no security-key, device-unlock, passkey or Touch ID control appears

#### Scenario: Extension pairing

- **WHEN** a user connects the browser extension
- **THEN** no message or branch mentions a security key, and the existing approval flow works unchanged

### Requirement: Account key material derives from the password only

The wrapping of each account's copy of the vault key SHALL depend on the account password and its stored KDF parameters only. Vault format version 3 SHALL remain readable and writable unchanged for password-only accounts.

#### Scenario: Existing password-only account after the change

- **WHEN** a vault created before this change and converted with the documented offline steps is opened by the new build
- **THEN** every existing account logs in with its old password and decrypts its entries and attachments

#### Scenario: Factor-wrapped material

- **WHEN** an account record carries key material marked as wrapped with a second factor
- **THEN** it is treated as a damaged record and login fails; it is never decoded

### Requirement: Schema 11 contains no hardware-factor or device-unlock tables

New vaults SHALL be created at SQLite schema 11 without `user_security_keys`, `user_device_unlock_policies`, `user_device_unlocks` or `user_native_device_unlocks`. A vault at schema 10 SHALL be refused by the application; it is converted once, offline, by the documented operator procedure that first verifies those four tables are empty.

#### Scenario: Fresh vault

- **WHEN** the backend starts on an empty data directory
- **THEN** the created database has `user_version` 11 and none of the four tables

#### Scenario: Old schema

- **WHEN** the backend or `nedra-admin check` opens a schema-10 vault
- **THEN** it refuses it as an unsupported schema and does not modify it

#### Scenario: Conversion with enrolled factors

- **WHEN** the offline procedure finds a row in any of the four tables
- **THEN** it aborts without changing the vault and tells the operator why

### Requirement: Removed code and dependencies are gone

The repository SHALL contain no WebAuthn, FIDO2, security-key, device-unlock, biometric, Secure Enclave or Touch ID code, strings, documentation, configuration, dependency or CI step, except historical CHANGELOG entries and the offline conversion procedure in `docs/UPDATING.md`, which must name the four removed tables to verify and drop them.

#### Scenario: Repository search

- **WHEN** the tree is searched for `webauthn`, `fido2`, `security_key`, `securityKey`, `device_unlock`, `deviceUnlock`, `biometric`, `Secure Enclave`, `Touch ID`, `WEBAUTHN_RP_IDS`
- **THEN** no match remains outside `CHANGELOG.md` history and the table names inside the conversion procedure in `docs/UPDATING.md`

#### Scenario: Builds

- **WHEN** backend modules are imported and the frontend, extension and desktop crate are built
- **THEN** all succeed without the removed dependencies
