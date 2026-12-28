# Tasks

## 1. Workflow

- [ ] 1.1 In `.github/workflows/desktop.yml` add a job that outputs the platform list by `github.event_name` (`pull_request` → linux-x64 only; `workflow_dispatch` and `workflow_call` → all six) and make the build matrix read it with `fromJSON`. Verify by parsing the workflow and evaluating the selection for each of the three events.
- [ ] 1.2 Confirm `release.yml` still gets all six artifacts: diff shows no change to its inputs or to `publish`.

## 2. Repository settings

- [ ] 2.1 List the repository's required status checks (rulesets and branch protection via `gh api`). If they name the removed per-platform jobs, update them to the checks that run on a pull request. Record before/after.

## 3. Proof and review

- [ ] 3.1 Open a PR from the branch; verify its check list contains the Linux x64 Desktop job and no macOS or Windows job, that all checks pass and that the PR is mergeable; record the total wall time. Request independent review. Do not merge, tag or release.

## 4. After approval

- [ ] 4.1 Merge, dispatch the Desktop workflow once by hand on main and confirm all six platforms still run; archive this change.
