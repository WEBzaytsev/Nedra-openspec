# Proposal

## Why

`docs/EXTENSION.md` tells users to download `nedra-extension-chromium-X.Y.Z.zip` (and a Firefox package) from each GitHub release and check it against `SHA256SUMS`. The release workflow never builds or attaches them: release v5.0.8 carries only desktop installers, updater files, provenance and `SHA256SUMS`. There is no way to obtain the Chrome extension at all until a store listing exists, and that listing is still pending. `npm run package` in `extension/` already produces both zips and their checksums; they are simply not part of the release.

## What Changes

- The Release workflow builds the extension packages from the release commit (`npm run package` in `extension/`) and publishes `nedra-extension-chromium-X.Y.Z.zip` and `nedra-extension-firefox-X.Y.Z.zip` as assets of the same GitHub release, with their digests in the release `SHA256SUMS` and covered by the same publish verification as desktop artifacts.
- The release is not published if an extension package is missing or its digest does not match.
- `docs/EXTENSION.md` states only what a release really contains. The signed `.xpi` and the store listings are documented as not available until they exist (no promise of files that are not attached).

Not changed: desktop artifacts, container images, the extension's own code and manifest, store submission.

## Capabilities

### New Capabilities

- `extension-release`: which extension files every GitHub release must contain and how a user verifies them.

### Modified Capabilities

(none)

## Impact

- `.github/workflows/release.yml` (new extension job, `publish` needs it), `desktop/release/manifest.py` and `publish.py` (include the extension assets in the checksum list and upload), `docs/EXTENSION.md`.
- Depends on nothing in the hardware-key removal change; it should land before the 6.0.0 release so that release already carries the extension.
- Needs from the owner (not code): Mozilla signing credentials for a signed `.xpi`, and a Chrome Web Store developer account for the store listing. Both are out of scope here and are named in the docs as pending.
