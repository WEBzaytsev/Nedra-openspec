# continuous-integration Specification

## Purpose

Defines which checks run on pull requests, on schedule and on release, so that problems are caught without the cost of the full platform matrix on every change.

## Requirements

### Requirement: Pull requests build the desktop app on one platform

A pull request touching desktop, backend or frontend sources SHALL run the desktop build on Linux x64 only.

#### Scenario: Pull request

- **WHEN** a pull request changes files under `desktop/`, `backend/` or `frontend/`
- **THEN** the Desktop workflow runs one build job, Linux x64, and no macOS or Windows job starts

#### Scenario: Repository requirements

- **WHEN** the pull request's Desktop job passes and the other required checks pass
- **THEN** the pull request is mergeable; no required check refers to a job that does not run on pull requests

### Requirement: Releases and manual runs build every platform

The Desktop workflow SHALL run all six platform builds on manual dispatch and when called by the release workflow, and a release SHALL NOT be published unless every platform artifact exists.

#### Scenario: Manual dispatch

- **WHEN** a maintainer dispatches the Desktop workflow
- **THEN** macOS arm64 and Intel, Windows x64 and arm64, Linux x64 and arm64 all run

#### Scenario: Release

- **WHEN** a version tag starts the Release workflow
- **THEN** all six desktop builds run with signing and the publish job fails if any artifact is missing
