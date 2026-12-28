# extension-release Specification

## Purpose

TBD - created by archiving change publish-extension-release-assets. Update Purpose after archive.

## Requirements

### Requirement: Every release contains the extension packages

Each GitHub release SHALL contain `nedra-extension-chromium-X.Y.Z.zip` and `nedra-extension-firefox-X.Y.Z.zip`, built from the release commit, where X.Y.Z is the release version.

#### Scenario: Release assets

- **WHEN** a stable release is published
- **THEN** its assets include both extension zips alongside the desktop artifacts

#### Scenario: Version mismatch

- **WHEN** the version inside an extension package differs from the release version
- **THEN** the release is not published

#### Scenario: Missing package

- **WHEN** either extension package is absent when the release is assembled
- **THEN** the release is not published

### Requirement: Extension packages are verifiable

The release `SHA256SUMS` SHALL list the digest of each extension package, and the publish step SHALL verify those digests before publishing.

#### Scenario: User verification

- **WHEN** a user downloads an extension zip and `SHA256SUMS` and runs `sha256sum -c` on it
- **THEN** the check passes for an untampered file

#### Scenario: Publish verification

- **WHEN** an extension package does not match its listed digest at publish time
- **THEN** the release is not published

### Requirement: Documentation describes only what exists

`docs/EXTENSION.md` SHALL name only files that a release actually contains and SHALL state which install routes (signed Firefox package, store listings) are not available.

#### Scenario: Install instructions

- **WHEN** a user follows the Chromium install steps
- **THEN** every file they are told to download exists in the latest release
