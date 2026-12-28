# Design

## Context

- `pass.nlab.ltd` currently routes all of `/` (except `/api*`, `/mcp*`) straight into `nedra-frontend:3000`, with no room for a second, unrelated site on that domain without breaking the app's own routing. See proposal.md - Why.
- Nikita corrected the initial domain choice: the landing page belongs on `nedra.zip` (a domain he already owns, now a Cloudflare zone), not on a `pass.nlab.ltd` subpath or subdomain. This removes any need to touch the existing app's Caddy block or container.
- Lab host (`/root/lab`) already runs every other service as Caddy site blocks + Docker Compose services on one shared Docker network; new services follow that same pattern (see `docker-compose-deployment-ops`, `caddy-reverse-proxy` skills).
- DNS: `nedra.zip` and `www.nedra.zip` A records already point at the lab's public IP (`46.72.31.17`), DNS-only (grey-clouded), so Caddy's own automatic HTTPS (not Cloudflare's edge TLS) issues the certificate — identical to how every other lab-hosted domain in the Caddyfile works.

## Goals / Non-Goals

**Goals**
- Ship a static, fast-loading marketing page for Nedra at `nedra.zip`.
- Keep it fully decoupled from the app's deployment lifecycle: a landing-page deploy must never touch `nedra-backend`/`nedra-frontend` or their Compose service definitions.
- Reuse Nedra's brand identity (colors, fonts) without reusing or depending on the Gravity UI application bundle.

**Non-Goals**
- No server-side logic, forms, newsletter signup, or any data collection on the landing page in this change.
- No SEO/analytics tooling beyond basic meta tags (out of scope unless requested later).
- No change to `pass.nlab.ltd`'s Caddy block, containers, or auth boundary.

## Decisions

- **Static site, no framework runtime in production.** Build a static HTML/CSS/JS site (a lightweight bundler such as Vite for authoring convenience is fine) and serve the built output via a minimal `nginx:alpine` container. Rationale: a marketing page has no dynamic state; a static container is the smallest correct solution and matches the "smallest complete change" expectation — no Node/SSR runtime to operate or patch in production. Alternative considered: reuse the Nedra frontend's React/Gravity UI stack — rejected because nedra-project's design system is scoped to the authenticated app, and pulling in the whole app toolchain for a handful of static sections is unnecessary weight.
- **Own repository, own Compose service.** `WEBzaytsev/Nedra-land` holds the site source and its own `Dockerfile`; the lab's `/root/lab` compose/Caddy config gets one new service (`nedra-land`) and one new Caddy site block, added next to — not inside — the existing `pass.nlab.ltd` block.
- **Brand tokens copied, not shared as a package.** Reuse the same brand constants Nedra already uses (`#B5F602` / `#A3E602`, Martian Grotesk/Martian Mono) directly in the landing site's own CSS. No new shared `@nedra/brand` package — that would be infrastructure nobody asked for, for two repos.
- **DNS-only Cloudflare record.** Keep `proxied: false` so Caddy's existing Let's Encrypt automation (already proven for every other lab domain) issues and renews the certificate directly; this avoids introducing a second TLS termination point (Cloudflare edge) with a different trust/renewal model than the rest of the lab fleet.

## Risks / Trade-offs

- [Risk] A new public Caddy site block on a shared host could be mis-scoped and accidentally expose the wrong upstream. → Mitigation: Caddy block only ever proxies to the new `nedra-land` container on the internal Compose network; apply the same `security_headers`/`common-encode`/`rate_limit` imports every other public lab site uses, and verify with a direct `curl -H Host: nedra.zip` style check before the real DNS cutover (DNS already resolves, so verify post-deploy against the live domain).
- [Risk] Shared host already runs concurrent builds for other projects (Tunnly, etc.) — a deploy here could race with them. → Mitigation: the deploy step follows the same pre-flight check used for Nedra's own releases (`docker-compose-deployment-ops`): confirm no active `buildkitd`/`compose up|pull|down|restart|create` for unrelated projects before mutating the shared compose file.
- [Risk] Reusing Nedra's brand colors without the application's installed accessibility-reviewed component library could reintroduce contrast or focus issues from scratch. → Mitigation: the design/implementation tasks explicitly require a keyboard/contrast pass (see spec scenario "Keyboard navigation") before acceptance.

## Migration Plan

1. Design: produce the landing page's content, layout and visual states (desktop + narrow viewport, focus states) as the `designer` profile's deliverable — no production code changes in this step.
2. Implementation: build the static site in `Nedra-land` from the approved design, wire up CTAs to `https://pass.nlab.ltd` and `https://github.com/WEBzaytsev/Nedra`, containerize it, verify locally (build, responsive check, keyboard pass).
3. Deploy: add the `nedra-land` Compose service and the `nedra.zip`/`www.nedra.zip` Caddy block on the lab host, following the existing pre-flight/backup discipline used for Nedra app releases; verify `https://nedra.zip` and `https://www.nedra.zip` serve the built site with valid TLS, and that `pass.nlab.ltd` is unaffected.
4. Architect/acceptor (this session) reviews each stage's evidence before promoting to the next.

Rollback: the new Caddy block and Compose service are additive — removing them (or reverting the lab config commit) restores the exact pre-change state; nothing about the existing `pass.nlab.ltd` block is modified, so there is no app-side rollback needed.

## Open Questions

- Final page copy/tone (playful vs. formal) is left to the design step; it does not change the spec's observable requirements above.
