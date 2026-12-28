# Proposal

## Why

Every pull request that touches `desktop/**`, `backend/**` or `frontend/**` starts the Desktop workflow: six native builds (macOS arm64 and Intel, Windows x64 and arm64, Linux x64 and arm64) that produce full installers. A dispatch run on 2026-11-30 spent 82 runner-minutes (macOS Intel 21 min, Windows arm64 21 min, four others 9–11 min); the Intel macOS job of the current PR had been running for over 30 minutes. macOS minutes are billed at ten times the Linux rate. The rest of CI (backend lint and types, frontend lint, image builds) finishes in under a minute. The slow, expensive part does nothing a pull request needs beyond proving that the desktop app still builds.

The release workflow already builds and signs all six platforms from the release tag (`desktop.yml` is reused with `release: true`), so the full matrix on every pull request duplicates what the release proves.

## What Changes

- A pull request runs the Desktop workflow on one platform only (Linux x64), enough to prove that the Tauri crate, the Python sidecar and the frontend bundle still build together.
- The full six-platform matrix runs only on manual dispatch and on release, as today.
- The required status checks of the repository are updated to the checks that still exist on a pull request.

Not changed: CI (ruff, ty, ESLint, Prettier, image builds), the release pipeline and its signing, the content of desktop artifacts.

## Capabilities

### New Capabilities

- `continuous-integration`: which checks a pull request must pass and which builds run only for releases.

### Modified Capabilities

(none)

## Impact

- `.github/workflows/desktop.yml` (matrix selection by event), repository branch/ruleset required checks.
- Risk accepted: a macOS- or Windows-specific break is found by the release run or by a manual dispatch, not by the pull request. A maintainer can start the full matrix on any branch by hand before a release.
