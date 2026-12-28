# Tasks

## 1. Workflow

- [x] 1.1 In `.github/workflows/desktop.yml` add a job that outputs the platform list by `github.event_name` (`pull_request` → linux-x64 only; `workflow_dispatch` and `workflow_call` → all six) and make the build matrix read it with `fromJSON`. Verify by parsing the workflow and evaluating the selection for each of the three events. — PR WEBzaytsev/Nedra#3; отбор по событию: pull_request→[linux-x64], workflow_dispatch и workflow_call→все шесть (прогон шага локально)
- [x] 1.2 Confirm `release.yml` still gets all six artifacts: diff shows no change to its inputs or to `publish`. — git diff origin/main -- .github/workflows/release.yml пуст; inputs и publish не менялись

## 2. Repository settings

- [x] 2.1 List the repository's required status checks (rulesets and branch protection via `gh api`). If they name the removed per-platform jobs, update them to the checks that run on a pull request. Record before/after. — rulesets=[] , rules/branches/main=[], branch protection 404 — обязательных проверок нет, менять нечего

## 3. Proof and review

- [x] 3.1 Open a PR from the branch; verify its check list contains the Linux x64 Desktop job and no macOS or Windows job, that all checks pass and that the PR is mergeable; record the total wall time. Request independent review. Do not merge, tag or release. — PR #3: проверки platforms + linux-x64 (8m35s) + CI зелёные, без macOS/Windows, mergeable CLEAN; PR открыт 13:30:33Z, последний прогон закончен 13:42:39Z (~12 мин); ревью запрошено, не смержен

## 4. After approval

- [x] 4.1 Merge, dispatch the Desktop workflow once by hand on main and confirm all six platforms still run; archive this change. — merged as PR #3; manual dispatch of Desktop on main expanded to all six platforms (run 52307960979, cancelled after the jobs started to save minutes).
