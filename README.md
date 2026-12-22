# Walletify – Marketing & Legal Site

Static GitHub Pages (Jekyll) site for [walletify.org](https://www.walletify.org). Provides a Turkish-first marketing landing page with an English alternative, localized legal pages, store redirects, and AdMob verification (`app-ads.txt`).

> For contributor conventions, roles, review rules, architecture details, and current work, read [HANDBOOK.md](HANDBOOK.md).

---

## Pages & Routes

| URL | File | Purpose |
| --- | --- | --- |
| `/` | `index.md` | Turkish landing page (default) |
| `/en` | `en.html` | English landing page |
| `/privacy` | `privacy.md` | Turkish Privacy Policy |
| `/terms` | `terms.md` | Turkish Terms of Service |
| `/delete-account` | `delete-account.md` | Turkish Account Deletion instructions |
| `/en/privacy` | `en/privacy.md` | English Privacy Policy |
| `/en/terms` | `en/terms.md` | English Terms of Service |
| `/en/delete-account` | `en/delete-account.md` | English Account Deletion instructions |
| `/android` | `android.html` | Redirect → Google Play |
| `/ios` | `ios.html` | Redirect → Apple App Store |
| `/landing/` | `landing.html` | Redirect → `/` with App Store UTM tags (App Store marketing/support URL) |
| `/app-ads.txt` | `app-ads.txt` | Google AdMob publisher verification file |

---

## Structure

```text
walletify-legal-pages/
├── HANDBOOK.md           # Process, conventions, architecture & current work
├── README.md             # This file
├── _config.yml           # Jekyll config — do not delete
├── CNAME                 # Custom domain: www.walletify.org — do not delete
├── app-ads.txt           # AdMob verification — do not delete
├── _layouts/
│   └── default.html      # Shared layout (nav, footer, dark theme)
├── assets/
│   └── css/
│       └── style.css     # All styles (no external CSS frameworks)
├── index.md              # Turkish landing page (/)
├── en.html               # English landing page (/en)
├── privacy.md            # Turkish Privacy Policy (/privacy)
├── terms.md              # Turkish Terms of Service (/terms)
├── delete-account.md     # Turkish Account Deletion (/delete-account)
├── en/
│   ├── privacy.md        # English Privacy Policy (/en/privacy)
│   ├── terms.md          # English Terms of Service (/en/terms)
│   └── delete-account.md # English Account Deletion (/en/delete-account)
├── android.html          # Store redirect (/android)
├── ios.html              # Store redirect (/ios)
└── landing.html          # App Store listing URL → home with UTM tags (/landing/)
```

---

## Requirements & Dependencies

- **Production:** GitHub Pages with built-in Jekyll support. No Node, npm, bundlers, or external JS/CSS frameworks are required.
- **Local preview (optional):** Ruby and Jekyll installed locally (`TODO: verify` preferred local Ruby/Jekyll version).

---

## Setup & Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/handybald/walletify-legal-pages.git
   cd walletify-legal-pages
   ```
2. Preview locally with Jekyll (optional):
   ```bash
   jekyll serve
   ```
   Open `http://localhost:4000` in a browser.

> Note: Running `jekyll build` or `jekyll serve` writes output to `_site/`. Check `git status` before committing so generated build files are not modified unintentionally.

---

## Testing & Verification

There is no automated test suite in this repository. Before and after publishing changes:

1. Check Jekyll front matter (`permalink`, `lang`, `layout`, `landing`) on modified files. Pages under `en/` must specify an explicit `/en/...` permalink because `_config.yml` defaults to `permalink: /:basename`.
2. Preview Turkish (`/`, `/privacy`, `/terms`, `/delete-account`) and English (`/en`, `/en/privacy`, `/en/terms`, `/en/delete-account`) pages on desktop and mobile widths.
3. Verify live URLs after deployment:
   - `https://www.walletify.org/`
   - `https://www.walletify.org/en`
   - `https://www.walletify.org/privacy`
   - `https://www.walletify.org/terms`
   - `https://www.walletify.org/delete-account`
   - `https://www.walletify.org/en/privacy`
   - `https://www.walletify.org/en/terms`
   - `https://www.walletify.org/en/delete-account`
   - `https://www.walletify.org/android` → Google Play
   - `https://www.walletify.org/ios` → Apple App Store
   - `https://www.walletify.org/landing/` → `/` with App Store UTM query parameters
   - `https://www.walletify.org/app-ads.txt`

---

## Deployment (GitHub Pages)

1. Ensure GitHub Pages is configured at **Settings → Pages → Deploy from branch → `main` / `(root)`** with custom domain `www.walletify.org` (`CNAME`).
2. Push reviewed changes to `main`.
3. Wait 1–3 minutes for GitHub Pages to build and publish.
4. Run the live URL checks above.

---

## Updating Content

- **Landing page copy (TR):** `index.md`
- **Landing page copy (EN):** `en.html`
- **Navigation / layout:** `_layouts/default.html`
- **Styles:** `assets/css/style.css`
- **Legal pages (TR):** `privacy.md`, `terms.md`, `delete-account.md`
- **Legal pages (EN):** `en/privacy.md`, `en/terms.md`, `en/delete-account.md`
- **Store & listing redirects:** `android.html`, `ios.html`, `landing.html`

Do not rename or delete `_config.yml`, `CNAME`, or `app-ads.txt`.

---

## App & Store Integration Reference

### Walletify App GitHub Actions Secrets
```text
PRIVACY_POLICY_URL    = https://www.walletify.org/privacy
TERMS_OF_SERVICE_URL  = https://www.walletify.org/terms
```

English routes used by the app:
```text
https://www.walletify.org/en/privacy
https://www.walletify.org/en/terms
```

### Store & Verification URLs
| Use | URL |
| --- | --- |
| App Store – Marketing & Support URL | `https://www.walletify.org/landing/` |
| Google Play – Account Deletion (TR) | `https://www.walletify.org/delete-account` |
| Account Deletion (EN) | `https://www.walletify.org/en/delete-account` |
| Privacy Policy (TR / EN) | `https://www.walletify.org/privacy` · `https://www.walletify.org/en/privacy` |
| Terms of Service (TR / EN) | `https://www.walletify.org/terms` · `https://www.walletify.org/en/terms` |
| AdMob App Verification | `https://www.walletify.org/app-ads.txt` |

---

## Notes

- Store and listing redirect pages use `<meta http-equiv="refresh">` + `window.location.replace` + an HTML fallback link.
- Walletify provides portfolio tracking tools only and is not financial advice; the disclaimer appears on all landing pages and in the footer.
