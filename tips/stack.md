# The Stack

Frontend, backend, infrastructure, payments. What to use, what to skip, libraries worth knowing.

---

## Opinions on what to use

### Tech stack red flags — what to avoid when starting an app

One practitioner's strong opinions. Take with context — these aren't universal — but several hold up well.

| Avoid | Use instead |
|---|---|
| Supabase (as primary) | Convex, Neon, or Better-Auth |
| Clerk (auth) | Better-Auth |
| Supabase Storage / AWS S3 | Cloudflare R2 (cheapest) |
| Namecheap | Porkbun or Cloudflare |
| MongoDB | (just don't) |

**Source:** @dovep_c on Threads
**Note:** R2-over-S3 for cost is widely supported. Better-Auth over Clerk is worth investigating for arrangementLab. The rest are opinions, not gospel.

---

## Frontend

### Pretext — text layout 500x faster than the DOM

A tiny TypeScript library that measures and lays out text far faster than the DOM by bypassing browser text measurement. Built by the dev behind React, ReasonML, and Midjourney's frontend.

[github.com/chenglou/pretext](https://github.com/chenglou/pretext)

**Source:** @marc.kaz on Threads
**Note:** Watch for canvas-based UI work (e.g. arrangementLab). Foundational concept even if not used directly.

### Design inspiration and asset sites

Five sites to browse for looks, backgrounds and motion. All loaded and checked 2026-11-28.

- [grainient.supply](https://grainient.supply): 1000+ gradients, animated gradients and grainy textures. Subscription for unlimited downloads.
- [aligncanvas.com](https://aligncanvas.com): turns an image into 3D motion (126 templates, from 3D carousels to liquid glass). Export MP4, GIF or PNG, free in the browser. Good for product-shot clips of app screens.
- [bookofshapes.com](https://bookofshapes.com): generative SVG patterns you tune live, then download as SVG or paste into Figma. Free, commercial use included.
- [featured.club](https://featured.club): hand-picked gallery of website designs, tools, and Framer and Webflow templates. Inspiration only.
- [horizonx.so](https://horizonx.so): animated shader backgrounds, textures, mockups, Figma UI kits and React components made for Claude Code, Cursor and Lovable. Check the licence and price before using anything in a build.

**Source:** @basit.designs on Threads (screenshot from Tom)
**Vetted:** 2026-11-28 · VERIFIED · each site loaded and its own description read; nothing downloaded or bought
**Note:** These are browsing sources, not rules. Anything taken into a build still goes through design.md (palette fresh per project, no purple/blue glow, one shader surface per screen). Paid packs need Tom's yes against lean burn. Candidate for the design.md §5 resource list if he finds himself using one.

---

## Infra / deploy

### Custom domain on Vercel with Cloudflare DNS — the two rules that matter

Launching a domain onto an existing Vercel project is two halves, and each has one non-obvious gotcha.

**Half 1 — Cloudflare DNS records:**

- A record: `@` → `76.76.21.21`
- CNAME: `www` → `cname.vercel-dns.com`
- **Both must be DNS only (gray cloud), not proxied.** Cloudflare will actively nag you to proxy them ("Proxying is required for most security and performance features") — ignore it. Orange-cloud proxying breaks Vercel's SSL certificate issuance AND its renewals, so a proxied record can work today and kill the site at the next cert renewal months later. Vercel is already the CDN; Cloudflare proxying adds nothing here.

**Half 2 — tell Vercel the domain belongs to the project.** DNS alone gives you a Vercel 404; the project has to claim the domain so Vercel mints the cert.

- Dashboard route: project → Settings → Domains → add both apex and www.
- **If the dashboard login is unreachable** (embedded browser, remote session — Vercel's passkey 2FA can't complete its WebAuthn ceremony outside a real browser profile), the CLI device-code flow works from any terminal: `npx vercel login` prints a `vercel.com/oauth/device?user_code=XXXX-XXXX` URL, approve it on any logged-in device, and the CLI is authenticated. Then:
  ```
  npx vercel domains add <domain> <project> --scope <team-slug>
  npx vercel domains add www.<domain> <project> --scope <team-slug>
  ```

**Verify like you mean it** (a 200 on the old .vercel.app URL proves nothing about the new domain):

```
dig +short <domain> A               # expect 76.76.21.21
curl -sI https://www.<domain>       # expect 200
echo | openssl s_client -connect www.<domain>:443 -servername www.<domain> 2>/dev/null | openssl x509 -noout -dates
```

**Gotcha at verification time:** your local Mac resolver may have cached the domain's pre-launch NXDOMAIN and keep failing after the whole internet resolves it. Check against `@1.1.1.1` / `@8.8.8.8` before panicking; `sudo dscacheutil -flushcache` clears the local cache.

**Source:** AF Auto Mechanics launch, Aug 2026 — afautomechanics.com registered, DNS'd, attached, and serving with a valid cert inside an hour, with every one of these gotchas hit along the way.

---

## Payments

### Prefer hosted checkout links over server-side checkout

Two ways to take money with Polar — same tradeoff applies to Stripe, LemonSqueezy, and Paddle:

- **Hosted checkout link** — a static `buy.polar.sh/...` URL you just open. No credential anywhere in the money path.
- **Server-side checkout** — your backend POSTs to the provider's API with an access token, mints a session, redirects the user.

Server-side buys custom flows, metadata, and dynamic pricing. It also buys a **silent single point of failure**: the token expires or gets revoked, checkout starts returning 500, and nothing tells you. Revenue quietly goes to zero while the app looks perfectly healthy.

Learned the expensive way. Of three products, the two on hosted links (arrangementLab, DriveMosaic) kept taking money without incident. The one on server-side checkout sat **broken for 59 days** on an expired token — undetected, because nothing watches a checkout nobody tests.

**Rules:**

1. **Default to hosted links for v1.** Nothing in the path can expire.
2. **If you truly need server-side checkout, ship monitoring in the same PR** — a synthetic that hits the endpoint on a schedule and alerts on any non-2xx. Untested payment code is not revenue.
3. **Fail fast and loud on missing config.** `Bearer ${process.env.TOKEN}` with an unset var cheerfully sends the literal string `Bearer undefined`, and the provider returns a generic auth error identical to a real expired token. Guard the env vars up front and return a distinct status (503) so misconfiguration is legible at a glance.
4. **Verify the money path before calling anything "live."** Probe the real checkout endpoint. A 200 on the marketing site tells you nothing about whether a customer can actually pay you.

**Note:** Polar's current checkout API is `POST /v1/checkouts/` with a `products` **array**. The older `/v1/checkouts/custom/` with a `product_id` scalar still routes but is undocumented — don't build on it. Auth is checked before body validation, so a 401 tells you nothing about whether your payload shape is correct.

### Strix — autonomous AI pen-testing agent (pre-launch security QA)

Open-source agent (`github.com/usestrix/strix`, Apache-2.0) that runs a target app dynamically, injects payloads, and writes a working proof-of-concept for each real vulnerability — active exploitation, not a static scan. `pipx install strix-agent`; needs Docker running and Python 3.12+; set `STRIX_LLM` + `LLM_API_KEY`; `strix --target ./dir | https://staging-url | openapi.json`. Results land in `agent_runs/<name>/`. Runs fully local with your own key; there is also a hosted `app.strix.ai` (don't use it — ships the target off-device) and a paid Enterprise tier.

**Source:** [github.com/usestrix/strix](https://github.com/usestrix/strix) · install per [freeCodeCamp walkthrough](https://www.freecodecamp.org/news/how-to-use-strix-the-open-source-ai-agent-for-security-testing/)
**Vetted:** 2026-10-06 · VERIFIED (repo + docs read; not yet run on Tom's Mac)
**Note:** Use for pre-launch QA on Tom's own apps and, with written permission, insurance client sites that embed Bindery. Local CLI only; staging + synthetic data; cost scales with LLM calls so cap the first run. Full guardrails in claude-sync/skills/strix-pentest.
**Status:** promoted → claude-sync/skills/strix-pentest, 2026-10-06
