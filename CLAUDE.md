# CLAUDE.md

Guidance for Claude Code in this repository.

## Organization architecture

For cross-product or platform decisions, consult the [AI Slam architecture vision](https://github.com/Anaxiatech-AB/docs/blob/main/architecture/vision.md) and [engineering platform strategy](https://github.com/Anaxiatech-AB/docs/blob/main/engineering/platform-strategy.md). Products remain independently deployable; Ocean Discovery is a reference deployment, not a product constraint. Use the shared product boundaries and terminology; distinguish shipped capabilities from roadmap integration. Preserve repository-specific ADRs and instructions; resolve conflicts explicitly. Read only relevant sections for the task.

## Project Overview

Anaxiatech AB company website (anaxiatech.se): a bilingual (EN/SV) static site built with **Astro 4**, deployed to **Cloudflare Pages** from `main`. It presents Anaxiatech's products (Crackz, Survey Ops, Surface Ops / ROV Pilot) and consulting work in AI, DevSecOps, simulation and subsea systems.

**Tech stack**: Astro (`output: 'static'`), plain CSS, no UI framework, no client JS framework.
**Theme**: Dark Catppuccin Mocha palette with aqua accent (`--aqua: #5eead4`); tokens in `src/styles/tokens.css`.

## Commands

```bash
npm ci            # install
npm run dev       # dev server, http://localhost:4321
npm run build     # static build to dist/
npm run preview   # serve dist/
npx tsc --noEmit  # typecheck: the only check that catches a missing/extra i18n key
```

There are no tests. `npm run build` and `npx tsc --noEmit` must both pass; then check the changed pages in the browser at both `/en/` and `/sv/` (desktop and mobile width) and look at the console.

## Deployment

- Push to `main` → Cloudflare Pages builds and deploys (`.claude/push-to-main-allowed` records that direct pushes to main are allowed here).
- `.github/workflows/deploy.yml` only runs `npm ci && astro build` as a build check; it does not deploy.
- `public/_redirects` (Cloudflare) sends `/` → `/en/`; `src/pages/index.astro` is a JS fallback that honours a `lang=sv` cookie.
- `public/CNAME` and DNS: don't touch. `verify-dns.sh` is a local DNS check helper.

## Layout

```
astro.config.mjs        static output, trailingSlash: 'always', i18n en (default) + sv, manual routing
src/
  layouts/Base.astro    <head>, nav, footer, language switch
  pages/
    index.astro         root redirect
    en/index.astro      EN homepage
    sv/index.astro      SV homepage
    en/products/index.astro, sv/products/index.astro   → render <AiSlam lang=…/>
    en/apps/…           Apps section (Anaxis Scoring: overview, privacy, support), English only; SV nav links to it as "Appar (EN)"
  components/
    AiSlam.astro        products page (AI Slam = Survey Ops + Crackz; Surface Ops + ROV Pilot section)
    CrackzTour.astro    Crackz screenshot tour on the homepage
    Apps.astro, AppDoc.astro   apps overview and app doc pages (copy in i18n/apps.ts)
  i18n/
    types.ts            Translations interface for homepage copy
    en.ts, sv.ts        homepage copy
    products.ts         products-page copy (ProductsCopy interface + en/sv strings)
  styles/tokens.css     design tokens (colors, type)
  styles/site.css       all component styles
public/                 served as-is: assets/ (screenshots, previews, video), fonts/, favicon, sitemap.xml
```

### Copy and i18n: read before changing text

- **Both homepages share one markup.** `src/pages/en/index.astro` and `src/pages/sv/index.astro` are identical apart from the `i18n/en` vs `i18n/sv` import, `lang`, and `/en/` vs `/sv/` links. All visible copy (including alt text and captions) comes from `en.ts` / `sv.ts`. A text change is a change to `en.ts` + `sv.ts`, not to the markup. A markup change must be made to both pages. The safest way is to edit the SV page and regenerate EN: `sed 's#/sv/#/en/#g; s#i18n/sv#i18n/en#g; s#lang="sv"#lang="en"#g' src/pages/sv/index.astro > src/pages/en/index.astro`.
- A missing key does **not** fail `npm run build`; it silently renders empty (verified). `npx tsc --noEmit` does fail on it, so run it after any i18n change.
- List-valued copy (e.g. `consulting.svcNDeliver`) is a `string[]`, not a `' · '`-joined string, because items themselves can contain `·`.
- The products page is fully driven by `src/i18n/products.ts` for both languages. Adding a field means updating the `ProductsCopy` interface and both `en` and `sv`.
- Always change EN and SV together. Swedish copy should read as natural Swedish, not word-for-word translation.

### Homepage section IDs (used by nav and cross-links)

`#crackz`, `#survey-ops`, `#surface-ops`, `#capabilities`, `#industries`, `#projects`, `#about`, `#consulting`, `#engagements`, `#contact`. Products page links use `/en/products/#surface-ops` etc. Don't rename IDs without updating every link.

### Contact

The contact section is a `mailto:theresia.lundgren@anaxiatech.se` link. There is no form backend. (`.github/workflows/contact-form.yml` and `CONTACT_FORM_SETUP.md` belong to an older GitHub-Issues form approach and are unused by the Astro site.)

## Legacy files: do not edit for site changes

The repo still contains the pre-Astro Jekyll/GitHub Pages site: root `index.html`, `assets/` (css/js/images), `_config.yml`, `robots.txt`, `crackz-hero-mockup.html`, and a stale `README.md`. They are **not** part of the Astro build. Site assets go in `public/`, pages in `src/`. Ask before deleting the legacy files.

## Content rules

- Product claims must match the real state of the product repos (e.g. Surface Ops / ROV Pilot live in `../../subbaltica/surface-ops`). Don't overstate: say "in development" or "not yet rig-verified" when that's the truth, and label illustrations as illustrative.
- Don't publish customer-confidential details, internal hostnames or vessel or rig specifics without the owner's OK.
- Screenshots and media go in `public/assets/`. Give `<img>` real `width`/`height`, `loading="lazy"` below the fold, and descriptive `alt` text in both languages.
- External links: `rel="noopener noreferrer"` when using `target="_blank"`.

## Conventions

- CSS: use the tokens in `tokens.css`; don't hardcode colors. Component-style class names (`.product`, `.surface-feature__grid`), BEM-like but not strict.
- Keep accessibility at WCAG AA contrast on the dark background.
- No new npm dependencies without a reason; the site is intentionally just Astro.
