# CLAUDE.md — mesuesja.com

Conventions and guardrails for anyone (human or AI) working in this repo. Read before editing.

## Project purpose
mesuesja.com is an Albanian-language educational content platform for children grades 1–5 (architected to hold broader content). It publishes structured, CMS-driven materials — lessons, worksheets, PDFs, books, Islamic stories, activities, and parent/teacher advice — discoverable by grade, subject, and type. SEO is the primary growth channel. The platform must be ready to add paid content and subscriptions later without re-architecting.

Primary users: parents and teachers (the deciders) and children (the consumers). Adults must trust it instantly; content must feel friendly to kids.

## Tech stack
- **Next.js (App Router)** + **TypeScript** — SSR/SEO-first.
- **Headless CMS** — Sanity (primary) or Payload (if monetization-in-one-repo is chosen). Confirm before building.
- **Tailwind CSS** + CSS design tokens.
- **ISR / tag-based revalidation** for CMS content.

## Folder structure rules
```
/app            routes only — thin: fetch + compose. No business logic, no CMS client.
/components     dumb, reusable, presentational UI. Props only. NEVER fetch data.
/features       feature modules composing components + data (materials, books, search).
/lib            pure utilities — seo/, access.ts, payments/, formatting, constants.
/cms            the ONLY place that talks to the CMS. client.ts + queries/<collection>.ts
/types          shared TS types (generated from CMS schema where possible).
/styles         design tokens, global css, tailwind theme extensions.
/public         static assets, default OG image, favicons.
/content-config enums/maps mirrored from CMS (material-types, grades, nav).
```
**Hard rules**
- All CMS access goes through `/cms`. No component or page imports the CMS client directly.
- `/app` pages are thin: fetch via `/cms`, render via `/features` + `/components`.
- `/components` never fetch data and never reference the CMS.
- Shared types live in `/types`; never redefine them locally.

## Component rules
- One component = one folder: `Component.tsx` (+ co-located styles).
- Presentational, prop-driven, typed. No data fetching inside components.
- Cards (`MaterialCard`, `BookCard`, `BlogCard`) share a base layout primitive — do not duplicate card chrome.
- Filtering and pagination are **URL-param driven** (shareable, back-button-safe, SEO-friendly). No hidden client-only filter state.
- `DownloadButton` / `BookCard` must render a premium **locked state** when `isPremium` is true, today.

## SEO rules
- Every public page implements `generateMetadata` fed from the CMS `seo` object with fallbacks (title → `title`, description → `excerpt`, ogImage → cover).
- One canonical per content item → its detail URL. Filtered/param listing pages canonicalize to the clean base.
- JSON-LD on every template: LearningResource/CreativeWork (materials), Book (books), Article (blog), Organization + WebSite+SearchAction (site), BreadcrumbList (listings). Builders live in `/lib/seo/jsonld.ts`.
- `app/sitemap.ts` generated dynamically from CMS. `app/robots.ts` disallows `/api/*`, param search results, and reserved `/account`, `/dashboard`.
- Slugs: lowercase, hyphenated, **ASCII only (no diacritics)**, human-readable, never CMS IDs. Subject slugs must not start with `klasa-` (reserved for grades).
- URL patterns: `/materiale/klasa-[n]`, `/materiale/[subject]/[slug]`, `/libra/[slug]`, `/edukim-islam/[slug]`, `/keshilla/[slug]`.
- Grade and subject pages carry unique CMS-authored intro copy — these are top SEO pages, never boilerplate.
- Every image needs alt text. `locale: 'sq_AL'`.

## CMS rules
- Content model is the source of truth. Collections: Materials, Books, Categories, Grades, Subjects, Authors, BlogPosts, IslamicStories, DownloadableFiles, Testimonials, FAQs.
- Taxonomy (Grade, Subject, Category) is always a **reference**, never free text on a material.
- `materialType` is a CMS enum — the front-end reads it, never hardcodes the list. Type→icon/color mapping lives in `/content-config/material-types.ts`.
- `isPremium` (and `price` where relevant) exist on Materials/Books/Files from day one. Respect in UI now; gate in Phase 2.
- All editable text (About, Contact, FAQs, testimonials) comes from the CMS. No hardcoded content.

## Styling rules
- All colors/fonts/spacing come from tokens in `/styles`. **No hardcoded hex values in components.**
- Palette: cream bg `#FBF8F3`, primary blue `#4F9CD9`, green `#5FBF8B`, soft pink `#F2A9C4` (Islamic-section accent), navy `#1E2A4A` (text + outlines).
- Type: Fredoka/Baloo 2 (display) + Source Sans 3/Nunito Sans (body), line-height 1.6 body.
- Rounded cards (12–20px), navy hairline outlines, soft shadows, generous spacing.
- **Mobile-first**: design at 360px, scale up. Touch targets ≥ 44px. WCAG AA contrast.
- Friendly but premium — not childish, no clip-art energy.

## What NOT to do
- ❌ Do not fetch from the CMS inside `/components`.
- ❌ Do not hardcode content, the material-type list, hex colors, or routes.
- ❌ Do not put business logic in `/app` route files.
- ❌ Do not expose CMS IDs in URLs; do not use diacritics in slugs.
- ❌ Do not client-render public content pages (kills SEO).
- ❌ Do not build auth, payments, or dashboards in MVP — only the `isPremium` UI + `canAccess()` stub.
- ❌ Do not store grade/subject as strings on materials — use references.
- ❌ Do not duplicate card/layout chrome — extract a shared primitive.
- ❌ Do not build all components then all pages — ship vertical slices.

## Development workflow
- Branch per task; small PRs mapped to the task list in the guideline doc.
- Ship **vertical slices**: get one material fully working end-to-end (CMS → query → detail → SEO → download) before widening to all pages.
- Lint + typecheck must pass before merge. No `any` without justification.
- Validate SEO with Google Rich Results Test and an OG/social debugger before marking SEO tasks done.
- Test responsiveness at 360 / 768 / 1024 / 1440 each time UI changes.
- Keep `/content-config` enums in sync with CMS enums.

## Production expectations
- Lighthouse: Performance, SEO, Accessibility, Best Practices all ≥ 90 on key templates.
- All public pages SSR/ISR; images optimized via `next/image` (configure CMS image domains).
- Proper `loading.tsx`, `error.tsx`, and `not-found.tsx` per route group.
- Env vars for CMS keys/tokens — never commit secrets.
- Caching/revalidation so CMS edits go live without redeploy.
- Analytics + download-event tracking wired before launch.
- No unused components, dependencies, or dead code in the production bundle.
- **Definition of done for launch:** the owner can publish a new material in the CMS and it appears live — fully SEO-optimized, responsive, and downloadable — with zero developer involvement.
