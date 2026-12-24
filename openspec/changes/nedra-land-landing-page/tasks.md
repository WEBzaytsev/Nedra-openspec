# Tasks

## 1. Design

- [ ] 1.1 Produce the landing page's content outline (hero, value proposition, feature highlights, security explanation, CTAs) and verify it covers every spec scenario in `specs/landing-page/spec.md` (product explanation, CTAs to app + source, responsive/accessible layout)
- [ ] 1.2 Produce desktop and narrow-viewport (~375px) layout/visual states using Nedra's brand tokens (`#B5F602`/`#A3E602`, Martian Grotesk/Martian Mono) and verify no horizontal overflow at either width
- [ ] 1.3 Specify focus/keyboard states for every CTA/link and verify each is visibly distinct from the unfocused state

## 2. Implementation

- [ ] 2.1 Scaffold the static site in `WEBzaytsev/Nedra-land` from the approved design (HTML/CSS/minimal JS, lightweight bundler such as Vite is fine) and verify `npm run build` (or equivalent) produces a `dist/`-style output
- [ ] 2.2 Implement all content sections from task 1.1 and verify each spec scenario's content is present on the built page
- [ ] 2.3 Wire the primary CTA to `https://pass.nlab.ltd` and the source-code link to `https://github.com/WEBzaytsev/Nedra` and verify both links resolve to the intended destination
- [ ] 2.4 Apply the approved responsive/accessible layout and verify no horizontal overflow at mobile (~375px), tablet and desktop widths, and that keyboard-only navigation reaches and activates every CTA with a visible focus state
- [ ] 2.5 Add a minimal `Dockerfile` (static build stage + `nginx:alpine` runtime stage) and verify the image builds and serves the site locally on a throwaway port

## 3. Deploy

- [ ] 3.1 Confirm Cloudflare DNS for `nedra.zip`/`www.nedra.zip` still resolves to the lab's public IP (already created, DNS-only) and verify with a direct DNS lookup
- [ ] 3.2 Add a `nedra-land` Compose service and a `nedra.zip`/`www.nedra.zip` Caddy site block on the lab host (`/root/lab`), reusing the existing `security_headers`/`common-encode`/`rate_limit` imports, and verify `docker compose config -q` passes without touching the existing `nedra-backend`/`nedra-frontend` service definitions or the `pass.nlab.ltd` block
- [ ] 3.3 Before mutating the shared host, verify no active `buildkitd`/`compose up|pull|down|restart|create` process belongs to an unrelated project
- [ ] 3.4 Deploy the `nedra-land` service and reload Caddy, then verify `https://nedra.zip` and `https://www.nedra.zip` serve the built landing page over valid HTTPS
- [ ] 3.5 Verify `https://pass.nlab.ltd` is unaffected (same containers, same digests, same response) after the deploy

## Workflow follow-up

- Archive this change once the architect/acceptor has reviewed and accepted the design, implementation and deploy evidence.
- Verify the archived spec lands in `openspec/specs/landing-page/spec.md` in the `nedra-openspec` store.
