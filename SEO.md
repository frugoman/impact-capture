# SEO notes for impactcapture.frusoft.dev

Site: static page in `docs/`, served by GitHub Pages (`main` / `/docs`, CNAME `impactcapture.frusoft.dev`, HTTPS enforced). It already existed; this pass only closed the technical baseline.

## Audit (`seo-audit.mjs`)
- Before (2026-11-09): **10/21**. Missing: canonical, JSON-LD, SoftwareApplication, robots.txt, sitemap.xml, guides.
- After (live, 2026-11-09): **18/21**. Remaining failures (hreflang, apple-itunes-app, App Store link) do not apply: no /es/, macOS app distributed via Homebrew. OG image is 800x420; a 1200x630 version would be better.

## Demand (WebSearch, 2026-11-09, qualitative: no GSC data yet)
Real, steady topic: "brag document" / "brag doc" (Julia Evans' post, HackMD, ClickUp, DEV, Hashnode all rank). Competition is mostly generic templates and PM/HR content; few address *senior engineers' invisible work* or *capturing at the time*. No Mac menu-bar app dedicated to this showed up (closest: Done, Briefly, AccomplishMint, all iOS or generic). Demand is modest and niche; this is a small, honest opportunity, not a growth engine.

## Guide candidates (ranked)
1. **How to keep a brag document engineers actually use**: written, `guides/brag-document/`.
2. Write a self-review with AI from your notes (brag doc to self-review): the log-to-review half of guide 1, split out if GSC shows impressions.
3. What to include in a brag document as a senior engineer (influence, mentoring, risk spotted, with examples).
4. Brag document template (Markdown), copyable. Competitive.
5. How to remember what you did this year for performance review.
6. Prepare for a promotion packet / staff-engineer evidence: only if 1-3 get impressions.

Do not write more until Search Console (Domain property `sc-domain:frusoft.dev`) shows which queries get impressions.

## Notes
- The guide is a draft for Nico's review before merging to `main` (a push to `main` redeploys Pages).
- The guide quotes no metrics from the app; verify the "ask at natural breaks" claims match the shipping version (taken from README).

## Analytics
- GA4 measurement ID `G-63X2MQ10D2`, loaded via `docs/analytics.js` (unchanged copy of the playbook's `site-analytics.js`) on `/`, the guide and the 404. Consent Mode v2, default denied; banner Accept/Decline; Do Not Track sends nothing.
- Events: `page_view`, `cta_click` (download buttons carry `data-cta="download"`), `guide_read` (50% scroll on guides). No App Store link exists (macOS, Homebrew/GitHub), so no `pt`/`ct` campaign tokens. JSON-LD `downloadUrl` left untagged.
- The home page privacy block now says the app has no telemetry and that the website uses consented analytics. No separate privacy page exists.
- Reading data: see playbook `reference/analytics.md`.

## llms.txt
`docs/llms.txt` is generated from sitemap.xml (served at /llms.txt). Regenerate after each new guide: `node ~/.claude/skills/frusoft-playbook/scripts/llms-txt.mjs --dir docs --host impactcapture.frusoft.dev --name "Impact Capture" --summary "<1-2 sentences>" [--about "<paragraph>"]`, then commit it.
