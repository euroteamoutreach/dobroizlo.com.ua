# PRD Changelog

This file tracks material deviations from the PRD discovered during implementation. It is the record of the "never silently deviate" rule.

## Format

Each entry records one deviation or decision:

```text
### YYYY-MM-DD — [file changed]

**What changed:** One-sentence description of the change.

**Why:** The rationale — what was wrong, what was discovered, or what prompted the pivot.

**Category:** Correction | Discovery | Pivot
```

**Categories:**

- **Correction** — The PRD was wrong or inconsistent.
- **Discovery** — Implementation revealed something the PRD didn't anticipate.
- **Pivot** — A deliberate decision to change direction.

## Guidelines

- **Newest entries first** — add new entries at the top of the Entries section.
- Log when the PR is created, not after it's merged.
- The "why" is required — a change without rationale is not useful.
- Skip typo fixes and formatting corrections.
- At natural breakpoints (end of a phase, or 10+ accumulated entries), fold changes back into the PRD files themselves during a sync session.

---

## Entries

### 2026-12-15 — `03-site-structure.md` §"Notes on Configuration" (English root)

**What changed:** `/en/` now redirects (302) to `/en/distributors/` instead of returning a 404. Other missing `/en/*` paths still get the English 404 page.

**Why:** The distributor page is the only English page, so the English root was a dead end for anyone who typed or trimmed a URL to it. The redirect is temporary rather than permanent so cached redirects don't get in the way if an English homepage is added later.

**Category:** Discovery

### 2026-11-19 — `01-architecture.md` §"JavaScript: Alpine.js (Minimal)", `01-architecture.md` §"Summary of Technology Decisions", `04-templates.md` §"Base Layout (`baseof.html`)", `06-risks-and-future.md` §"Low Risk"

**What changed:** Alpine.js is no longer loaded from the jsDelivr CDN. It is an npm devDependency bundled through `js.Build` (`assets/js/main.js` via a shared `layouts/partials/js-bundle.html` partial, which the per-page scripts now use too), fingerprinted with SRI in production, and rendered after the `page-js` block. The "Alpine.js CDN" low-risk item is removed since the dependency no longer exists.

**Why:** The site already bundled its own page scripts with `js.Build` while pulling the framework underneath them from a third party. Self-hosting removes a third-party request (consistent with self-hosted Umami), adds SRI, and matches the ETO sister site. Shared CDN caching no longer helps, since browsers partition caches per site.

**Category:** Pivot

### 2026-11-17 — `01-architecture.md` §"Book Request Form: ComixDistro API" field table (study format)

**What changed:** The study-format radios no longer default to «Онлайн». The requester must choose one, and submitting without a choice is blocked client-side with the inline message «Оберіть формат навчання.». The field is marked required with an asterisk.

**Why:** The pre-selected default meant anyone who skimmed past the radios was silently recorded as wanting online study, and ComixDistro's enrollment email now acts on that value, so such a requester would wait for an activation link while the paper lessons they wanted never arrived. A blank invites a question; a wrong value looks like an answer. Agreed with Joshua; it costs one more deliberate click.

**Category:** Pivot

### 2026-11-17 — `01-architecture.md` §"Form Validation: Alpine.js + HTML5" (contact form)

**What changed:** The contact form now sets `novalidate`, keeps `required` on its inputs, wires `aria-invalid` / `aria-describedby` to the inline messages, and moves focus to the first invalid field on a blocked submit. This extends the book request form's `novalidate` exception to the contact form.

**Why:** The contact form had the same setup that caused the book request bug: a `type="email"` input with no `novalidate`, so the browser's native check could block submit and show its own bubble before Alpine's Ukrainian inline message and red outline appeared.

**Category:** Discovery

### 2026-10-06 — `01-architecture.md`, `06-risks-and-future.md` (book request phone and Nova Poshta destination)

**What changed:** Phone and the Nova Poshta depot are now required on the book request form, and the depot field accepts a parcel locker («Відділення або поштомат Нової Пошти»). This supersedes the "phone is optional" part of the email-validation entry below. The thank-you message now also says the book follows by Nova Poshta after Lesson 1.

**Why:** Lesson 1 goes by post to the home address, but the book itself ships by Nova Poshta, which needs both a destination and a recipient phone. Without them a request can't be fulfilled without chasing the requester. Lockers are more common than depots and usually closer, and single books do ship to them. Agreed with Joshua. The matching ComixDistro wording and server-side validation are `comix_distro#1103`, which must deploy no earlier than this change.

**Category:** Pivot

### 2026-10-06 — `01-architecture.md` §"Form Validation: Alpine.js + HTML5" (book request form)

**What changed:** The book request form sets `novalidate`, so the browser's native validation no longer runs as a first layer and Alpine.js owns all validation, with `required` kept on the inputs for assistive tech.

**Why:** With email required, the browser's `type="email"` check blocked submit on a malformed address and showed its own bubble in the OS language, so the Ukrainian inline message and field highlighting never appeared. A native first layer and custom inline messages conflict; the inline messages are the UX the PRD actually asks for.

**Category:** Discovery

### 2026-10-06 — `04-templates.md` §"Book Request Form Page (`page/book-request.html`)"

**What changed:** Required fields on the book request form carry a visible asterisk, explained by a legend above the form.

**Why:** Once email became required and phone optional, nothing on the form told a requester which fields they had to fill in until a submit failed.

**Category:** Discovery

### 2026-10-06 — `01-architecture.md`, `06-risks-and-future.md` (book request form validation)

**What changed:** Email is independently required on the book request form again and phone is optional, reversing the 2026-03-03 relaxation to "at least one of email or phone."

**Why:** ComixDistro is adding an enrollment email to the individual book request lifecycle (`comix_distro#1082`) and will require email on the public request path (`comix_distro#1083`), so a phone-only request could never be emailed. The form change must ship before or with that API change. The 2026-03-03 entry gives no rationale for the relaxation, and neither Joshua nor Nathan remembers one; it appears to have gone unexamined during the busy API switchover. Requesters with genuinely no email address are now handled by an admin recording the request by hand behind an explicit confirmation (`comix_distro#1083`), so the public form no longer needs to carry that case.

**Category:** Pivot

### 2026-06-23 — `ROADMAP.md` (Phase 10)

**What changed:** The Phase 10 "rename Hugo repository to `dobroizlo.com.ua`" task was completed via a fresh-repo rebuild rather than a simple rename: the cleaned `main` was pushed to a brand-new `euroteamoutreach/dobroizlo.com.ua`, made public (secret scanning + push protection enabled), Netlify was relinked to it, and the old personal-account bridge repo was archived.

**Why:** Going public was blocked by licensed Tailwind Plus snippets that survived an earlier history rewrite as dangling-but-still-fetchable commits. A fresh repo only ever receives objects reachable from the pushed branch, so it carries none of them — sidestepping the problem entirely (the GitHub-Support-GC route was unavailable, since the content isn't a rotatable credential). Org-owned + public also makes Netlify deploys free. Executed with zero downtime; full plan + verification in `euroteamoutreach/comix_distro#738`, which closed `joshukraine/dobroizlo.com.ua#50`.

**Category:** Pivot

### 2026-06-22 — `03-site-structure.md`

**What changed:** Rewrote the `hugo.toml` example in the "Hugo Configuration" section to reflect the shipped multilingual config — `defaultContentLanguage`/`enableRobotsTXT`, a `[languages]` block (uk default + en) with `locale`/`label` and per-language nested menus — replacing the stale pre-multilingual example (top-level `languageCode`/`title` and a top-level `[menus]` block).

**Why:** The multilingual migration logged on 2026-03-09 updated the prose but left this config example pre-multilingual. Surfaced by PR #79 and tracked as the PRD-sync item in the dust-off chore (#78). Doc-sync only — no code changed.

**Category:** Correction

### 2026-03-09 — `00-overview.md`, `03-site-structure.md`, `06-risks-and-future.md`

**What changed:** Added English translation of the distributor page using Hugo's built-in multilingual framework. The PRD listed "Multilingual support" as a non-goal. The implementation adds `[languages]` config, filename-based translation (`_index.en.md`), and `i18n/` string files — scoped to the distributor page only. English URL: `/en/distributors/`.

**Why:** The ComixDistro app (app.dobroizlo.com.ua) is fully internationalized in English and Ukrainian. Its sign-up/sign-in pages link back to the distributor info page on this static site. English-speaking donors and potential foreign distributors in Ukraine need to understand the distributor network, making a single-page English translation a practical requirement that the original PRD did not anticipate.

**Category:** Pivot

### 2026-03-03 — PRD sync: multiple files

**What changed:** Bulk PRD sync to reconcile accumulated documentation drift. Updated `01-architecture.md` (book request form → ComixDistro API, Cloudinary image hosting, contact form AJAX), `03-site-structure.md` (removed thank-you pages from tree/inventory, updated nav to 3 items, updated hugo.toml example), `04-templates.md` (replaced Thank-You Pages section with inline success messages, updated contact and book request form specs), `06-risks-and-future.md` (updated API URL, distributor link status), and `CLAUDE.md` (page count, tech stack, forms, URLs, layout table).

**Why:** Multiple implementation changes (contact form AJAX, ComixDistro API pivot, Cloudinary adoption, distributor page) were made across several PRs but the PRD files were not updated in sync. This entry covers the batch documentation update.

**Category:** Correction

### 2026-03-03 — `contact.html`, `contact.js`

**What changed:** Replaced the contact form's redirect-to-thank-you-page flow with AJAX submission via `fetch()` and an inline "Дякуємо!" success message. Deleted `content/kontakty/dyakuyemo.md` and `layouts/page/contact-thanks.html`. The form still submits to Netlify Forms but via JavaScript instead of a native form POST.

**Why:** Inline success messages provide a smoother UX — the user stays on the same page without a redirect/reload cycle. This matches the pattern already established by the book request form's ComixDistro API integration.

**Category:** Pivot

### 2026-03-03 — `cloudinary-img.html`, `hugo.toml`

**What changed:** Added a Cloudinary image partial (`layouts/partials/cloudinary-img.html`) and a `cloudinaryCloudName` parameter in `hugo.toml`. Some images are now served via Cloudinary CDN with on-the-fly transformations instead of exclusively from local `static/img/` files.

**Why:** Cloudinary provides automatic format negotiation (WebP/AVIF), responsive sizing, and CDN delivery — a better approach for photographic images than serving unoptimized originals from the Hugo static directory. Structural SVGs and small assets remain local.

**Category:** Discovery

### 2026-03-03 — `book-request.html`, `hugo.toml`, `ROADMAP.md`, `06-risks-and-future.md`

**What changed:** Replaced Netlify Forms submission on the book request form with an Alpine.js `fetch()` call to the ComixDistro API (`POST /api/v1/book_requests`). Removed all Netlify Forms plumbing (hidden inputs, `data-netlify`, honeypot). Added inline success message (replacing redirect to thank-you page), server-side error display, network error handling, and a new `nova_poshta_depot` field. Validation updated so at least one of email or phone is required (previously email was independently required). API URL is configurable via `bookRequestApiUrl` in `hugo.toml`.

**Why:** ComixDistro Phase 12 API is now live. This eliminates the Netlify Forms 100/month submission limit and centralizes book request data in the ComixDistro app where it can be managed alongside distributor workflows.

**Category:** Pivot

### 2026-02-24 — `06-risks-and-future.md`, `ROADMAP.md`

**What changed:** Expanded ComixDistro Integration section to document the planned book request form API integration (ComixDistro Phase 12), updated ComixDistro status to "deployed", added distributor portal link URL and API switchover to post-launch roadmap, cross-referenced Netlify Forms volume risk with the long-term API migration.

**Why:** ComixDistro has progressed through deployment and into operational polish. Its PRD now specifies a public JSON API for individual book requests that will replace the Hugo site's Netlify Form. Documenting this integration now ensures the Phase 7 form design anticipates the future switchover.

**Category:** Discovery
