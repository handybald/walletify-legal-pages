# Walletify Legal & Marketing Site Handbook

> **Single source of truth for `walletify-legal-pages`** (static Jekyll / GitHub Pages site serving `https://www.walletify.org`).
> Last updated: 2026-12-20 (latest commit on `main`: `3c07dc1`).

---

## 1. How to Use This Handbook

- **One process document per repository:** `HANDBOOK.md` at the repository root is the **only** living process document in this repo. `README.md` is the standard GitHub overview and setup guide; when anything conflicts, follow `HANDBOOK.md` and fix or note the drift.
- **Read this first** before editing pages, layouts, CSS, redirects, `CNAME`, `app-ads.txt`, or analytics snippets. Audience: any human or AI contributor working on `walletify.org`.
- **Update in the same change:** Whenever you discover a non-obvious Jekyll/GitHub Pages quirk, cross-repo URL dependency, or new decision, record it in `HANDBOOK.md` in the same change.
- **Historical archive lives outside the repo:** Prior Project OS records and cross-repo planning notes live outside this repository (referenced here as *Project OS archive*). Do not create `.projectos/`, `CLAUDE.md`, `AGENTS.md`, `*_SUMMARY.md`, `*_PLAN.md`, `NOTES.md`, or `TODO.md` files in this repo unless explicitly instructed by the Owner.
- **Secret & PII hygiene:** Never write secrets, tokens, API keys, passwords, private keys, chat/user IDs, or e-mail addresses into `HANDBOOK.md` or `README.md`. Refer to them by file or variable name only (e.g., the contact address in `privacy.md` / `terms.md` / `delete-account.md`, or `LegalConfig.supportEmail` in the Walletify app repo).

---

## 2. Project at a Glance

### What This Site Is
`walletify-legal-pages` is the static **GitHub Pages (Jekyll)** marketing and legal site for **[walletify.org](https://www.walletify.org)** (`CNAME`: `www.walletify.org`), supporting the Walletify mobile app (`com.walletify.app`, iOS App Store ID `6775041963`).
- **Languages:** Turkish-first (`lang: tr`, default) with an English alternative (`lang: en`).
- **Public developer name:** `otfudev` (displayed across all legal pages).
- **Mandatory regulatory positioning:** Walletify provides portfolio tracking tools only — it is **not** a broker, exchange, bank, or financial advisor, and displayed prices are informational only (`index.md`, `en.html`, `_layouts/default.html`, `privacy.md`, `terms.md`).
- **Tech stack:** Pure static Jekyll (GitHub Pages built-in build), one HTML layout (`_layouts/default.html`), one CSS stylesheet (`assets/css/style.css`), Markdown/HTML content pages, and standalone HTML redirect pages. Zero Node, npm, or external JS/CSS frameworks.

### Live Routes & External Consumers
| URL | Source File | Lang / Layout | Purpose & External Consumers |
| --- | --- | --- | --- |
| `/` | `index.md` | `tr` / `default` (`landing: true`) | Turkish landing page (default) with store CTAs, CSS mockup, feature cards, disclaimer. |
| `/en` | `en.html` | `en` / `default` (`landing: true`) | English landing page. |
| `/privacy` | `privacy.md` | `tr` / `default` (`.prose`) | Turkish Privacy Policy. Used by Walletify app (`PRIVACY_POLICY_URL` / `LegalConfig`) and store listings. |
| `/terms` | `terms.md` | `tr` / `default` (`.prose`) | Turkish Terms of Service. Used by Walletify app (`TERMS_OF_SERVICE_URL` / `LegalConfig`) and store listings. |
| `/delete-account` | `delete-account.md` | `tr` / `default` (`.prose`) | Turkish Account Deletion instructions. Required by Google Play and linked from legal pages & app. |
| `/en/privacy` | `en/privacy.md` | `en` / `default` (`.prose`) | English Privacy Policy. Used by Walletify app (EN locale) and store listings. |
| `/en/terms` | `en/terms.md` | `en` / `default` (`.prose`) | English Terms of Service. Used by Walletify app (EN locale) and store listings. |
| `/en/delete-account` | `en/delete-account.md` | `en` / `default` (`.prose`) | English Account Deletion instructions. |
| `/android` | `android.html` | `tr` / `none` | Redirect → Google Play (`com.walletify.app`). |
| `/ios` | `ios.html` | `tr` / `none` | Redirect → Apple App Store (`id6775041963`, Turkish storefront `?l=tr`). |
| `/landing/` | `landing.html` | `tr` / `none` | Redirect → `/?utm_source=app_store&utm_medium=store_listing&utm_campaign=landing` (`noindex`, canonical `/`). Used as Apple App Store marketing & support URL in the Walletify app repo's Fastlane metadata. |
| `/app-ads.txt` | `app-ads.txt` | plain text | IAB `app-ads.txt` publisher verification file for Google AdMob. |

---

## 3. Where We Are Now

- **Production state:** Live on GitHub Pages at `https://www.walletify.org` from `main` (HEAD `3c07dc1`).
- **Recently completed (2026-12-19):**
  - Added `landing.html` (commit `3c07dc1`) so `/landing/` — previously returning 404 while configured as the Apple App Store marketing and support URL in the Walletify repo's Fastlane metadata — now redirects cleanly to `/` with App Store UTM tags (`utm_source=app_store&utm_medium=store_listing&utm_campaign=landing`). Verified live; App Store ASO settings left unchanged.
  - Established single-handbook governance (`HANDBOOK.md` + `README.md`, no `.projectos/` in repos).
- **Open items & technical debt:**
  - **No website analytics (`H-16`, deferred by Owner):** The site has no visit or click-source tracking, so UTM tags appended by `/landing/` are not yet captured. Cookieless **GoatCounter** or **Plausible** is preferred over Google Analytics (which would require a cookie banner). Blocked until the Owner creates the account.
  - **Stale `_site/` tracked in git (`WLP-1`):** `_site/` (13 generated HTML/asset files from commit `3aeb884`) is committed in the repo and there is no `.gitignore`. It is already out of date (missing `app-ads.txt`, `landing.html`, and current `README.md`). Needs verification of GitHub Pages build settings before untracking and ignoring `_site/`.
  - **No automated checks:** No CI workflow, link checker, or pinned `Gemfile` exists in this repository.

---

## 4. Current Work / To-Do List

*(No repo-local Project OS task index exists in `walletify-legal-pages`; `H-16` is carried over from the Walletify cross-repo roadmap / Project OS archive, and `WLP-*` tracks repository-specific items.)*

| ID | Item | Status | Notes |
| --- | --- | --- | --- |
| **H-16** | Add cookieless visit & click-source tracking to `walletify.org` | `deferred (owner)` | Site currently has no analytics. Prefer cookieless **GoatCounter** or **Plausible** over Google Analytics (avoids cookie banner). Owner creates the account first; then add the snippet to `_layouts/default.html` and verify `/landing/` UTM tracking. (Project OS archive) |
| **WLP-1** | Verify whether `_site/` build output should be untracked and gitignored | `todo` | `_site/` is committed in git and already stale (missing `app-ads.txt`, `landing.html`, latest `README.md`). `TODO: verify` in GitHub **Settings → Pages** that GitHub Pages builds from `main / (root)` via Jekyll and ignores `_site/`; if confirmed, remove `_site/` from git and add `_site/` to `.gitignore`. |
| **WLP-2** | Confirm how commit `3aeb884` ("Regenerate localized legal site") was produced | `todo` | No generator script exists in this repo (`file_index.txt`). `TODO: verify` whether `3aeb884` was simply a local `jekyll build` or run from a script in another repo. |
| **WLP-3** | Keep legal pages aligned when Walletify app data processors or flows change | `backlog` | Review `privacy.md`, `terms.md`, `delete-account.md` and `en/` counterparts whenever app SDKs, market data providers, or account flows change. Never edit legal copy without Owner approval. |
| **WLP-4** | Review English navbar logo & language-switcher destinations (`_layouts/default.html`) | `backlog` | On `/en*` pages, the `Walletify` logo links to `/` (Turkish) and the language toggle always returns to `/` or `/en` rather than the matching translated legal page. Low priority; confirm with Owner before changing. |

---

## 5. Roles

> **Mandatory review rule:** **An author never reviews their own work; reviews come from a different model family** (e.g., Claude writes → Codex or Gemini reviews; Codex writes → Gemini or Claude reviews).

### 1. Owner
- **Purpose:** Final legal, brand, domain, analytics-account, and publishing authority for `walletify.org`.
- **Responsibilities:** Approves legal copy and disclaimers, owns DNS/registrar, GitHub repository/Pages settings, AdMob `app-ads.txt`, and any future analytics account (`H-16`), and approves merges/pushes to `main`.
- **May:** Approve legal/marketing copy, change DNS/GitHub Pages settings, create third-party accounts, merge/push to `main`, and accept risk.
- **May not:** Bypass the independent review rule for code/layout changes without explicitly accepting the risk.
- **Handoff output:** Copy/legal sign-off, account credentials/snippets (non-secret public site IDs only), and merge/publish go-ahead.

### 2. Workspace Maintainer / Architect
- **Purpose:** Keeps `walletify-legal-pages` URLs, redirects, and tracking aligned with the Walletify mobile app repo, Fastlane store metadata, and store console settings.
- **Responsibilities:** Scopes changes, guards cross-repo URL contracts (`/landing/`, `/privacy`, `/terms`, `/delete-account`, `/app-ads.txt`), delegates implementation and cross-family review, and keeps `HANDBOOK.md` current.
- **May:** Plan changes, audit cross-repo links and Jekyll structure, update `HANDBOOK.md`, and write targeted changes when reviewed by a different model family.
- **May not:** Commit/push/merge without explicit authorization, change DNS/GitHub Pages settings, edit legal copy without Owner approval, or review their own work.
- **Handoff output:** Scoped change brief with URL/localization constraints, cross-repo impact notes, and updated `HANDBOOK.md`.

### 3. Developer
- **Purpose:** Implements scoped HTML, Markdown, CSS, Liquid, or redirect changes cleanly without breaking existing routes or styling.
- **Responsibilities:** Edits only in-scope files following §7, preserves TR+EN parity, verifies front matter/permalinks/escaping, and documents exact verification checks performed.
- **May:** Edit site source files within task scope and run local Jekyll preview/checks when available.
- **May not:** Modify legal text without explicit Owner instruction, rename/remove published routes (`_config.yml`, `CNAME`, `app-ads.txt`, `/landing/`, legal/store URLs), commit/push/merge without authorization, or self-approve their diff.
- **Handoff output:** Minimal diff, `file:line` summary, local/static verification results, and post-deploy URLs to check.

### 4. Reviewer / QA
- **Purpose:** Independent correctness, URL-safety, and bilingual-parity gate (must be a **different model family** from the author).
- **Responsibilities:** Reviews diffs with `file:line` evidence; checks Jekyll front matter (`permalink`, `lang`, `layout`), HTML/Liquid syntax, redirect targets & UTM/escaping logic, TR+EN parity, responsive CSS, and secret/PII hygiene; verifies live URLs after deploy when applicable.
- **May:** Inspect all files, request changes, or block merge/publish.
- **May not:** Review work they authored, push/deploy without authorization, or approve unverified claims.
- **Handoff output:** Severity-tagged review findings with `file:line` references, checks run, and pass / changes-requested verdict.

---

## 6. Last Session — Who Worked in Which Role

### 2026-12-19 Session (`/landing/` redirect & workspace governance)
| Who | Role | What they did |
| --- | --- | --- |
| Owner | Owner | Requested the `/landing/` redirect fix; kept App Store ASO metadata settings unchanged; deferred website analytics (`H-16`); decided on the single-handbook (`HANDBOOK.md`) rule and removing `.projectos/` from repos. |
| Claude (Anthropic, Opus) | Developer | Implemented `landing.html` redirecting `/landing/` to `/` with App Store UTM tags (commit `3c07dc1`), updated `README.md`, and verified the redirect live. |

### 2026-12-20 Session (Handbook creation)
| Who | Role | What they did |
| --- | --- | --- |
| Gemini | Author (handbook) | Created `HANDBOOK.md` and refreshed `README.md` to match the single-handbook workspace standard. |

---

## 7. Coding Habits

### Stack & Simplicity
- Keep the site **pure static Jekyll** compatible with GitHub Pages defaults — no Node, npm, bundlers, CSS frameworks, or client-side JS frameworks.
- Keep all styling in `assets/css/style.css` (dark slate theme `#0F172A`, header/footer `#111827`, cards `#1E293B`, brand orange `#F97316`, system font stack, responsive breakpoints at `900px` and `480px`).

### Jekyll Front Matter & Permalink Conventions
- `_config.yml` sets `permalink: /:basename` and `defaults.layout: default`.
- **Subdirectory permalink rule:** Every page under `en/` (or any new subdirectory) **must** set an explicit `permalink:` (e.g., `permalink: /en/privacy`) and `lang: en`, otherwise `/:basename` will flatten it to the root and collide with Turkish pages.
- **Landing pages (`index.md`, `en.html`):** Set `landing: true` in front matter so `_layouts/default.html` renders `{{ content }}` full-width instead of wrapping it in `<div class="prose">`.
- **Redirect pages (`android.html`, `ios.html`, `landing.html`):** Set `layout: none` and include all three redirect layers:
  1. `<meta http-equiv="refresh" content="0;url=...">` (HTML-escape `&` as `&amp;` in attributes),
  2. `<script>window.location.replace(...);</script>` (raw `&` in JS),
  3. Plain HTML `<a href="...">` fallback in `<body>`.
- **Search-engine hygiene on redirects:** Keep `<link rel="canonical" href="https://www.walletify.org/">` and `<meta name="robots" content="noindex">` on `landing.html`.

### URL Stability & Cross-Repo Contracts
- **Never rename or delete:** `_config.yml`, `CNAME`, `app-ads.txt`, `/`, `/en`, `/privacy`, `/terms`, `/delete-account`, `/en/privacy`, `/en/terms`, `/en/delete-account`, `/android`, `/ios`, or `/landing/` (including the trailing slash on `/landing/`).
- Treat `/landing/` as a stable App Store contract: if the destination ever changes, update the redirect target inside `landing.html` rather than removing `/landing/`.

### Localization, Legal Copy & Privacy Hygiene
- **Bilingual parity:** Keep Turkish and English landing pages, navigation/footer branches in `_layouts/default.html`, and legal pages aligned in structure and claims.
- **Legal text gate:** Do not modify `privacy.md`, `terms.md`, `delete-account.md`, or `en/*.md` unless explicitly requested and approved by the Owner. Whenever legal text is updated, update the **Son güncelleme** / **Last updated** date on both language versions.
- **Non-advice disclaimer:** Keep the tracker-only / non-financial-advice disclaimer visible on both landing pages and in the footer.
- **Analytics rule (`H-16`):** Only add a cookieless analytics snippet (GoatCounter or Plausible) to `_layouts/default.html` once the Owner creates the account. Never add cookie-setting trackers (e.g., Google Analytics) without Owner approval and a cookie consent banner.
- **Generated `_site/` files:** Do not manually edit files inside `_site/` (GitHub Pages builds from source; see `WLP-1`).

### Git & Commits
- `main` is the live GitHub Pages branch; pushes to `main` publish directly to `https://www.walletify.org`.
- Use concise, imperative commit subjects (matching existing history, e.g., `Redirect /landing/ to the home page with App Store UTM tags`).
- AI agents never commit, push, merge, or alter repo settings unless explicitly authorized for that task.

---

## 8. Testing Habits

This repository currently has **no automated test suite or CI workflow** (`TODO: verify` whether the Owner wants a lightweight HTML/link-check GitHub Action or prefers keeping the repo zero-CI). Verification relies on static checks, optional local Jekyll preview, and live post-deploy checks.

### Optional Local Preview
- Requires a local Ruby + Jekyll installation (no `Gemfile` is committed; `TODO: verify` exact local Jekyll version used on the Owner's machine).
- Run `jekyll serve` from the repo root and preview at `http://localhost:4000`.
- **Caution:** `jekyll build` / `jekyll serve` overwrites `_site/`, which is currently tracked in git (`WLP-1`). Check `git status` and avoid committing unintended `_site/` diffs.

### Pre-Push / Review Verification Checklist
1. **Front matter & permalinks:** Confirm `permalink`, `lang`, `layout`, `title`, and `landing` on every modified file; confirm all `en/` files have explicit `/en/...` permalinks.
2. **HTML & Liquid sanity:** Verify balanced tags in `_layouts/default.html`, `index.md`, `en.html`, and redirect pages; check `&amp;` escaping in HTML attributes vs. raw `&` in inline `<script>`.
3. **Bilingual parity:** Verify both TR and EN views (nav links, active class matching `page.url`, footer links, disclaimer, copy).
4. **Responsive layout (when CSS/HTML changes):** Check desktop (`>900px`), tablet (`<=900px`), and mobile (`<=480px`) viewports; verify no horizontal overflow.
5. **Scope & hygiene:** Confirm no unintended edits to legal text, `_config.yml`, `CNAME`, `app-ads.txt`, or `_site/`, and no secrets or e-mail addresses added to process docs.

### Post-Deploy Live Verification Checklist
Wait 1–3 minutes after pushing to `main`, then verify on `https://www.walletify.org`:
- **HTTP 200 pages:** `/`, `/en`, `/privacy`, `/terms`, `/delete-account`, `/en/privacy`, `/en/terms`, `/en/delete-account`, `/app-ads.txt`.
- **Redirects:**
  - `/android` → `https://play.google.com/store/apps/details?id=com.walletify.app`
  - `/ios` → `https://apps.apple.com/tr/app/walletify-portfolio/id6775041963?l=tr`
  - `/landing/` → `/?utm_source=app_store&utm_medium=store_listing&utm_campaign=landing` (and `/landing/?utm_source=custom` preserves `utm_source=custom` rather than overwriting it).
- **Rendered sanity:** Spot-check CSS loading (`/assets/css/style.css`), TR/EN nav links, and footer copyright year.

---

## 9. Release / Deployment Habits

### Hosting & DNS
- **Hosting:** GitHub Pages deployed from branch `main` / `(root)` (per `README.md`; `TODO: verify` exact GitHub **Settings → Pages** configuration and HTTPS enforcement toggle).
- **Custom domain:** `CNAME` pins `www.walletify.org`. External DNS records are managed by the Owner (`TODO: verify` DNS provider and whether apex `walletify.org` redirects to `www.walletify.org`).

### Standard Deployment Flow
1. Complete changes and independent cross-family review (§5, §8).
2. Obtain Owner approval (mandatory for legal text, `CNAME`, `app-ads.txt`, or analytics changes).
3. Push to `main`. GitHub Pages builds with Jekyll and publishes automatically in ~1–3 minutes.
4. Run the §8 Post-Deploy Live Verification Checklist against `https://www.walletify.org`.

### Rollback
- Revert the offending commit on `main` (`git revert <sha>`) and push. GitHub Pages automatically rebuilds and restores the previous version within ~1–3 minutes.

### Cross-Repo Release Coordination
- **Walletify mobile app:** `PRIVACY_POLICY_URL` and `TERMS_OF_SERVICE_URL` GitHub Actions secrets and `lib/config/legal_config.dart` point to `/privacy`, `/terms`, `/en/privacy`, `/en/terms`, and `/delete-account`.
- **Apple App Store (Fastlane metadata in Walletify repo):** Marketing and support URLs point to `https://www.walletify.org/landing/`.
- **Google Play Console:** Privacy Policy and Account Deletion URLs point to `/privacy`, `/en/privacy`, `/delete-account`, `/en/delete-account`; `/android` redirects to `com.walletify.app`.
- **Google AdMob:** Reads `https://www.walletify.org/app-ads.txt` to verify publisher authorization.

---

## 10. Definition of Done

Every change must satisfy all applicable items before merging or pushing to `main`:

- [ ] **Scope respected:** Only intended files changed; no accidental edits to legal text, `_config.yml`, `CNAME`, `app-ads.txt`, or `_site/`.
- [ ] **Jekyll & HTML verified:** Front matter (`permalink`, `lang`, `layout`), Liquid logic, canonical/noindex tags, and HTML attribute escaping checked.
- [ ] **Bilingual & disclaimer parity:** TR and EN views/pages stay consistent and retain the non-financial-advice disclaimer.
- [ ] **Independent review passed:** Reviewed by a **different model family** from the author with concrete `file:line` evidence.
- [ ] **Owner sign-off obtained:** Explicit Owner approval for any legal copy, DNS/`CNAME`, `app-ads.txt`, analytics, or publish action.
- [ ] **Live site verified:** All affected routes and redirects checked live on `https://www.walletify.org` after GitHub Pages finishes deploying.
- [ ] **Docs updated:** `HANDBOOK.md` (and `README.md` if public routes or setup changed) updated in the same change.

---

## 11. Architecture Map

### Repository Layout
```text
walletify-legal-pages/
├── HANDBOOK.md              # Single source of truth for process, conventions, decisions & work
├── README.md                # Standard GitHub overview, routes, setup & deployment guide
├── _config.yml              # Jekyll config (url, permalink: /:basename, default layout)
├── CNAME                    # Custom domain: www.walletify.org
├── app-ads.txt              # Google AdMob publisher verification file
├── _layouts/
│   └── default.html         # Shared HTML shell: head/meta, bilingual nav, prose wrapper, footer
├── assets/
│   └── css/
│       └── style.css        # Single stylesheet (dark theme, landing & prose styles, responsive)
├── index.md                 # Turkish landing page (/, lang: tr, landing: true)
├── en.html                  # English landing page (/en, lang: en, landing: true)
├── privacy.md               # Turkish Privacy Policy (/privacy)
├── terms.md                 # Turkish Terms of Service (/terms)
├── delete-account.md        # Turkish Account Deletion (/delete-account)
├── en/
│   ├── privacy.md           # English Privacy Policy (/en/privacy)
│   ├── terms.md             # English Terms of Service (/en/terms)
│   └── delete-account.md    # English Account Deletion (/en/delete-account)
├── android.html             # Standalone redirect (/android → Google Play, layout: none)
├── ios.html                 # Standalone redirect (/ios → App Store, layout: none)
├── landing.html             # Standalone redirect (/landing/ → / + App Store UTM tags, layout: none)
└── _site/                   # Stale Jekyll build output tracked in git (pending WLP-1)
```

### Rendering & Routing Mechanics
1. **Jekyll build (`_config.yml`):** Applies `layout: default` to all pages unless overridden (`layout: none`) and maps files to `/:basename` unless an explicit `permalink:` is declared.
2. **Shared shell (`_layouts/default.html`):**
   - Sets `<html lang="{{ page.lang | default: 'tr' }}">`, `<title>`, `<meta name="description">`, optional `<meta name="keywords">`, `<link rel="canonical">`, and `/assets/css/style.css`.
   - Switches navigation and footer links via `{% if page.lang == 'en' %}` and marks the active item by exact `page.url` comparison.
   - Renders `{{ content }}` directly when `page.landing` is true (`index.md`, `en.html`), or inside `<div class="prose">` for Markdown legal pages.
   - This is also the single insertion point for a future cookieless analytics snippet (`H-16`).
3. **Standalone redirects (`layout: none`):**
   - `android.html` and `ios.html` bypass `_layouts/default.html` and redirect immediately via `<meta http-equiv="refresh">` and `window.location.replace(...)`.
   - `landing.html` redirects `/landing/` to `/` while preserving any incoming query string that already contains `utm_source=` (otherwise injecting `utm_source=app_store&utm_medium=store_listing&utm_campaign=landing`) and preserving `window.location.hash`.
4. **Static root files:** `CNAME` configures GitHub Pages custom domain; `app-ads.txt` is served verbatim at `/app-ads.txt`.

---

## 12. Decisions Register

*(Plain-text IDs; cross-repo historical context lives in the Project OS archive.)*

| ID | One-line Decision | Status |
| --- | --- | --- |
| DEC-WLP-001 | Host `walletify.org` as a zero-framework static GitHub Pages (Jekyll) site at `www.walletify.org` (`CNAME`, `_config.yml`). | Accepted |
| DEC-WLP-002 | Serve Turkish as the default root site (`/`, `/privacy`, `/terms`, `/delete-account`) with English counterparts under `/en*`. | Accepted |
| DEC-WLP-003 | Display `otfudev` as the public developer name across all legal pages (`88e1fac`). | Accepted |
| DEC-WLP-004 | Publish `app-ads.txt` at site root for Google AdMob app verification (`d3db36d`). | Accepted |
| DEC-WLP-005 | Keep `/landing/` live (matching App Store Fastlane marketing/support URLs without altering ASO settings) and redirect to `/` with App Store UTM parameters (`3c07dc1`, 2026-12-19). | Accepted |
| DEC-WLP-006 | Prefer cookieless website analytics (GoatCounter or Plausible) over Google Analytics to avoid a cookie banner; defer implementation until Owner creates the account (`H-16`, 2026-12-19, Project OS archive). | Accepted (deferred) |
| DEC-WLP-007 | Maintain exactly one process document (`HANDBOOK.md`) at repo root plus standard `README.md`; keep Project OS archives outside repos (2026-12-19, Owner workspace rule). | Accepted |

### Invariants Every Change Must Respect
1. **Stable public URLs:** Never break or drop `/`, `/en`, `/privacy`, `/terms`, `/delete-account`, `/en/privacy`, `/en/terms`, `/en/delete-account`, `/android`, `/ios`, `/landing/`, or `/app-ads.txt`.
2. **Core GitHub Pages files intact:** Never delete or rename `_config.yml` or `CNAME`.
3. **Non-advice legal positioning:** Every marketing page, footer, and legal document keeps tracker-only / non-financial-advice disclaimers.
4. **Bilingual parity:** Turkish and English navigation, landing pages, and legal documents stay synchronized.
5. **Privacy-first tracking:** No cookie-based analytics without Owner legal approval and a consent banner.
6. **Secret & PII hygiene:** Never commit secrets or tokens; never put e-mail addresses in `HANDBOOK.md` or `README.md`.

---

## 13. Known Pitfalls & Lessons Learned

1. **`/landing/` 404 from cross-repo App Store metadata (2026-12-19):** The Walletify app repo's Fastlane metadata pointed Apple App Store marketing and support URLs to `/landing/`, which returned 404 until `landing.html` was added (`3c07dc1`). Always check the Walletify app repo (`lib/config/legal_config.dart`, `fastlane/metadata/`) before changing or retiring any URL.
2. **Global `permalink: /:basename` flattens subdirectories:** `_config.yml` sets `permalink: /:basename`. Any page inside `en/` (or any future subfolder) without an explicit `permalink:` in front matter will silently map to the root path and collide with Turkish pages.
3. **Stale `_site/` committed in git (`WLP-1`):** `_site/` is tracked in git and no `.gitignore` exists. It was last regenerated in `3aeb884` and is missing `app-ads.txt`, `landing.html`, and recent `README.md` edits. Editing `_site/` has no effect on GitHub Pages source builds, and running `jekyll build` locally will modify all tracked files in `_site/`.
4. **Trailing slash on `/landing/`:** `landing.html` intentionally uses `permalink: /landing/` (with trailing slash) to match the App Store listing URL. Removing the trailing slash can introduce mismatch/redirect issues for store crawlers.
5. **Active nav link matching in `_layouts/default.html`:** Nav active classes compare `page.url` strictly (e.g., `page.url == '/en/privacy'`). Changing a page's permalink format (such as adding a trailing slash) will break active highlighting unless `_layouts/default.html` is updated too.
6. **English header logo & language switcher destinations (`WLP-4`):** `_layouts/default.html` links `.nav-logo` to `/` even on English pages, and `.lang-switch` always links to `/` or `/en` rather than the equivalent translated legal page.
7. **UTM tags uncollected until `H-16` ships:** `/landing/` appends App Store UTM parameters, but no analytics script exists in `_layouts/default.html` yet, so visits are not currently recorded.
8. **HTML vs. JS query-string escaping on redirect pages:** In `<meta http-equiv="refresh">` and `<a href>`, `&` must be written as `&amp;`, while inline `<script>` strings use raw `&` (see `landing.html`).
9. **Legal copy drift risk:** `privacy.md` and `en/privacy.md` enumerate Walletify's third-party SDKs and market data providers. Whenever the mobile app changes providers or data flows, flag a legal review with the Owner rather than silently letting legal copy drift.

---

## 14. Changelog

Compiled from repository git history (newest first; no git tags exist in this repository).

- **Unreleased (2026-12-20):** Added root `HANDBOOK.md` as the single process document and refreshed `README.md` (added `/landing/` and `/app-ads.txt` documentation, local run/test/deploy sections, and link to `HANDBOOK.md`).
- **`3c07dc1` (2026-12-19):** Redirect `/landing/` to the home page with App Store UTM tags (`landing.html`, `README.md`); fixed 404 on App Store marketing/support URL.
- **`d3db36d`:** Publish `app-ads.txt` for AdMob app verification.
- **`3aeb884`:** Regenerate localized legal site (`_site/`).
- **`eb2a6f7`:** Localize account deletion navigation.
- **`839e1ab`:** Fix English legal navigation links.
- **`88e1fac`:** Use `otfudev` as public developer name.
- **`60e4a27`:** Add localized legal pages (Turkish & English Privacy Policy, Terms of Service, Account Deletion).
- **`b903934`:** Add Walletify marketing landing pages, custom dark-theme layout/CSS, and `/android` & `/ios` store redirects.
- **`8b224f1`:** Merge branch `main` of `github.com:handybald/walletify-legal-pages`.
- **`23dfd62`:** DNS update.
- **`3b5f3ed`:** Create `CNAME` (`www.walletify.org`).
- **`23fab2b`:** Update on Gmail (`TODO: verify` exact scope of early legal update).
- **`8b5f165`:** Initial commit.
