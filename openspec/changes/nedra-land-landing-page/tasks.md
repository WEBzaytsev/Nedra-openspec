# Tasks

## 1. Design

- [ ] 1.1 Produce the landing page's content outline (hero, value proposition, feature highlights, security explanation, CTAs) and verify it covers every spec scenario in `specs/landing-page/spec.md` (product explanation, CTAs to app + source, responsive/accessible layout)
- [ ] 1.2 Produce desktop and narrow-viewport (~375px) layout/visual states using Nedra's brand tokens (`#B5F602`/`#A3E602`, Martian Grotesk/Martian Mono) and verify no horizontal overflow at either width
- [ ] 1.3 Specify focus/keyboard states for every CTA/link and verify each is visibly distinct from the unfocused state

## 2. Implementation

- [x] 2.1 Scaffold the static site in `WEBzaytsev/Nedra-land` from the approved design (HTML/CSS/minimal JS, lightweight bundler such as Vite is fine) and verify `npm run build` (or equivalent) produces a `dist/`-style output — plain HTML/CSS (no bundler needed for a single static page), `npm run build` copies `src/` to `dist/`; verified `dist/index.html` + `dist/styles.css` + `dist/fonts/` produced.
- [x] 2.2 Implement all content sections from task 1.1 and verify each spec scenario's content is present on the built page — header/hero/features/security/closing-CTA/footer all ported from the approved mockup verbatim; verified by reading `dist/index.html` against `content-outline.md`.
- [x] 2.3 Wire the primary CTA to `https://pass.nlab.ltd` and the source-code link to `https://github.com/WEBzaytsev/Nedra` and verify both links resolve to the intended destination — verified via headless Chromium reading the rendered DOM: all 11 `a[href]` elements resolve to `https://pass.nlab.ltd/` or `https://github.com/WEBzaytsev/Nedra`.
- [x] 2.4 Apply the approved responsive/accessible layout and verify no horizontal overflow at mobile (~375px), tablet and desktop widths, and that keyboard-only navigation reaches and activates every CTA with a visible focus state — verified in a real headless-Chromium browser: `scrollWidth === clientWidth` at 375px/768px/1440px (no horizontal overflow), and a full Tab walk hit all 11 interactive elements in order with a visible double box-shadow focus ring on each.
- [x] 2.5 Add a minimal `Dockerfile` (static build stage + `nginx:alpine` runtime stage) and verify the image builds and serves the site locally on a throwaway port — `docker build .` succeeded; `docker run -p 18080:80` + `curl localhost:18080` returned HTTP 200 with the expected `<title>`.

## 3. Deploy

- [x] 3.1 Confirm Cloudflare DNS for `nedra.zip`/`www.nedra.zip` still resolves to the lab's public IP (already created, DNS-only) and verify with a direct DNS lookup — verified from both the agent host and the lab host via `socket.getaddrinfo`: both `nedra.zip` and `www.nedra.zip` resolve to `46.72.31.17`.
- [x] 3.2 Add a `nedra-land` Compose service and a `nedra.zip`/`www.nedra.zip` Caddy site block on the lab host (`/root/lab`), reusing the existing `security_headers`/`common-encode`/`rate_limit` imports, and verify `docker compose config -q` passes without touching the existing `nedra-backend`/`nedra-frontend` service definitions or the `pass.nlab.ltd` block — added `/root/lab/nedra-land/compose.yaml` (new dir, nginx-static convention mirrored from `welding-table-generator`) and an additive-only `nedra.zip, www.nedra.zip { import security_headers; import common-encode; import rl nedra_land 300; reverse_proxy nedra-land:80 }` block appended to the end of `caddy/Caddyfile`. `docker compose -f nedra-land/compose.yaml config -q` passes; `caddy validate` of the candidate Caddyfile passes; diff shows +7 lines only (the new block), zero lines touched in `pass.nlab.ltd`/`nedra-backend`/`nedra-frontend`. Not committed/pushed — staged for the coordinator's live cutover.
- [x] 3.3 Before mutating the shared host, verify no active `buildkitd`/`compose up|pull|down|restart|create` process belongs to an unrelated project — `ps aux` showed none at prep time and again right before finishing.
- [ ] 3.4 Deploy the `nedra-land` service and reload Caddy, then verify `https://nedra.zip` and `https://www.nedra.zip` serve the built landing page over valid HTTPS
- [ ] 3.5 Verify `https://pass.nlab.ltd` is unaffected (same containers, same digests, same response) after the deploy

## Workflow follow-up

- Archive this change once the architect/acceptor has reviewed and accepted the design, implementation and deploy evidence.
- Verify the archived spec lands in `openspec/specs/landing-page/spec.md` in the `nedra-openspec` store.
