# Tasks

## 1. Release workflow

- [x] 1.1 Add an extension job to `.github/workflows/release.yml` that runs `npm ci` and `npm run package` in `extension/` from the release commit, checks that the package version equals the `source` job version, and uploads the two zips as an artifact; make `publish` depend on it. Verify by running the same commands locally and listing the produced files. Evidence: npm run package gives chromium+firefox 5.0.8 zips; job in release.yml, publish needs it (PR #2).
- [x] 1.2 Extend `desktop/release/manifest.py` and `desktop/release/publish.py` so the extension zips are required inputs, appear in the release `SHA256SUMS`, and are uploaded with the other assets; a missing or mismatched file aborts before publishing. Verify with a local dry run on a temporary directory: complete set passes, each of a missing zip and a tampered zip aborts. Evidence: dry run of manifest.generate: full set passes, missing zip and tampered zip abort; publish.py re-verifies before create.
- [x] 1.3 Validate the workflow YAML (`actionlint` or a YAML parse) and confirm no existing desktop step changed behavior. Evidence: release.yml parses (PyYAML; no actionlint); diff touches only the new job, publish needs and download pattern.

## 2. Documentation

- [x] 2.1 Update `docs/EXTENSION.md` install section: Chromium zip and Firefox zip from the release with `SHA256SUMS`; state that the signed `.xpi` and the store listings are not available yet. Verify every file name in the doc matches the packager output. Evidence: docs/EXTENSION.md names only packager files; XPI and stores marked not available.

## 3. Review

- [x] 3.1 Open a PR to main with green required checks and request independent review. Do not merge, tag, release or archive. Evidence: PR #2.

## 4. After approval (separate gated step)

- [x] 4.1 Merge before the 6.0.0 release; after 6.0.0 is published, download both zips and `SHA256SUMS` from the real release, verify with `sha256sum -c`, load the Chromium zip unpacked in headless Chrome and confirm it starts; then archive this change. Evidence: v6.0.0 zips match SHA256SUMS; the Chromium zip starts unpacked in headless Chromium and shows its popup.
