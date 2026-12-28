# Design

## Decisions

1. **Select the matrix by event in the existing workflow.** `desktop.yml` keeps one matrix. A first job computes the list of platforms: `[linux-x64]` for `pull_request`, all six for `workflow_dispatch` and `workflow_call`. The build job takes the list through `fromJSON`. No second workflow and no duplicated steps.
2. **Linux x64 is the pull-request platform.** It is the fastest full build (about 11 minutes), uses the cheapest runner, and exercises the same Rust, sidecar and frontend code paths. Windows and macOS differences (installers, signing, native modules) are covered at release time.
3. **Release gate unchanged.** `release.yml` calls `desktop.yml` with `release: true`; that event runs all six platforms and the publish job still requires every artifact.
4. **Required checks are part of the change.** If the repository requires the six per-platform check names, removing five of them would block every pull request forever. The task lists the current required checks and updates them in the same step.
5. **Concurrency stays.** The existing `cancel-in-progress` group keeps a new push from running two matrices at once.

## Risks

- Platform-specific break discovered late: bounded by the pre-release manual dispatch, which the release notes procedure already expects.
- Check-name drift: verified by opening a pull request after the change and reading its check list.
