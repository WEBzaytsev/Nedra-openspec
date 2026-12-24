# Proposal

## Why

Nedra has no public-facing page that explains the product, its security model and how to get it — `pass.nlab.ltd` only serves the vault app itself (unlock screen), which is not a place to send a new visitor. A dedicated landing page at `nedra.zip` gives Nedra a marketing front door that explains the product and routes visitors to the existing app, without touching the app's own domain or login flow.

## What Changes

- Add a new static marketing site in `WEBzaytsev/Nedra-land`: hero/value proposition, feature highlights, security/privacy explanation, and calls to action that link out to the existing app (`https://pass.nlab.ltd`) and its source repository.
- Serve the site at `https://nedra.zip` (apex + `www`), built and deployed independently from the Nedra app (separate container, separate Caddy site block on the shared lab host). `pass.nlab.ltd` routing is unchanged.
- Visual design follows Nedra's established brand tokens (brand green `#B5F602`/`#A3E602`, Martian Grotesk/Martian Mono) but is its own promotional layout, not a copy of the application's Gravity UI screens.
- DNS for `nedra.zip` is hosted on Cloudflare (DNS-only, not proxied) pointing at the lab host's public IP so the lab's Caddy instance can issue and terminate TLS the same way it does for other lab-hosted domains.

## Capabilities

### New Capabilities

- `landing-page`: the public marketing site for Nedra — content sections, calls to action linking to the app and source, and the fact that it is reachable over HTTPS at `nedra.zip` independent of the app's own domain and deployment.

### Modified Capabilities

(none — the Nedra app and its `pass.nlab.ltd` deployment are unaffected)

## Impact

- New repository content: `WEBzaytsev/Nedra-land` (currently empty) gains the landing site's source and its own build/deploy workflow.
- Lab host (`/root/lab`): new Caddy site block for `nedra.zip`/`www.nedra.zip` and a new Compose service for the landing site container; no changes to the existing `nedra-backend`/`nedra-frontend` services or `pass.nlab.ltd` block.
- DNS: new Cloudflare zone records for `nedra.zip` and `www.nedra.zip` (already created, DNS-only, pointing at the lab's public IP).
- No change to the Nedra application's API, data model, or authentication.
