# SubQ Research Tools — deploy & activation notes (2026-12-23)

## What's built (LIVE preview now)
https://neilestate.github.io/research-calculators/
- index.html — tool grid + FAQ (AEO) + research-use notice
- dose-planner.html — NEW tool (concentration, per-injection draw, doses per vial, duration table)
- unit-converter.html — NEW tool (mg/mL ↔ µg/mL ↔ ng/µL ↔ % w/v)
- storage-reference.html — NEW quick-reference cards
- object-eraser.html — NEW: in-browser brush-mask object/text eraser (multi-scale push-pull fill +
  anisotropic diffusion, core unit-tested headlessly: no NaNs, gradient reconstruction err ~8 gray levels
  on synthetic tests; runs ~ms on small regions). Privacy-first positioning: YOUR images only, nothing
  uploaded. Phase-2 option: LaMa backend for large-area inpainting (Replicate token or self-host).
- Repo: github.com/neilestate/research-calculators (main → GitHub Pages, root)
- All pages carry research-use-only framing + JSON-LD (WebApplication/FAQPage), no products, no checkout.

## To publish on the REAL domain (peptidecalculate.online)
Needs ONE credential: a WordPress application password for peptidecalculate.online (user with edit_pages).
1. Create the 4 pages via /wp-json/wp/v2/pages (status publish) using the bundled HTML as page content,
   slugs: dose-planner, unit-converter, storage-reference (+ update landing grid links to relative paths).
2. Add the 3 new tool links into the existing calculator page (id 950) grid.
3. Publish sitemap.xml + robots.txt at the domain root (WP: add rewrite or host-level file).
4. Update the canonical placeholders in each page (github.io-replace-me → https://peptidecalculate.online/).
5. THEN the indexability decision:
   The WP site currently serves meta robots noindex,nofollow site-wide. For SEO/AEO to work it must be
   flipped to index,follow + verified in Google Search Console + sitemap submitted. DELIBERATE step
   because (a) the brand sites' navs link to it — dedupe check first (the calculator page content must
   stay unique vs any brand page), (b) once indexed, sponsor slots can activate. Recommend flipping it
   the same day the new tools publish, with Search Console verification in the same session.
6. Sponsor slots: placeholder markup reserved at the bottom of each tool page (footer band) — add the
   Stripe link only when a sponsor signs up (video model: nobody pays until traffic exists).

## Routines live (Hermes crons)
- 9:00 daily — ops check (4 pages 200 + title integrity + noindex-state watch)
- Mondays 9:00 — weekly AEO/SEO audit
- Fridays 9:30 — weekly 3-improvements proposal
All read-only, reporting to this chat.

## Compliance framing (baked in)
Research-use-only notices on every page, no medical claims, no product sales, no links to the 4 store
funnels. The site's brand link (Peptide Library) is informational.
