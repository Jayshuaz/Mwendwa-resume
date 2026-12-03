# Mwendwa-resume
Official portfolio
# Joshua Mwendwa — UI/UX Portfolio & Digital Products

A fast, zero-dependency portfolio and digital product storefront built with vanilla HTML, CSS, and JavaScript, paired with an Emerald Green, White, and Aqua Blue soft-glassmorphism UI.

Includes curated case studies from `github.com/jayshuaz`, a categorized **Software & Business Tools** catalog (featuring the **Small Business M-Pesa, Cash & Stock Profit Tracker**), and a **12-photo Kenya Nature Digital Images** collection with a full-resolution lightbox and direct Email/WhatsApp inquiry delivery.

---

## Features

### Portfolio (`#work`)
- **Selected Work**: End-to-end product design and engineering case studies with direct GitHub repository links and project inquiry pre-fill:
  - **Gems Signals** (`finding-gems-`) — Next.js 14, TypeScript, Tailwind CSS, Prisma & Radix UI location intelligence platform.
  - **BowelRhythm** (`GUT-HEALTH-TRACKER`) — Kotlin & Jetpack Compose (Material 3) local-first digestive health Android app with SQLCipher AES-256 encryption.
  - **Jayshuaz Software Solutions** (`jayshuaz-website`) — Short-term rental onboarding & custom hospitality website system.
  - **MaliTrack** (`TRACK_MALI`) — Deterministic Rust-to-WebAssembly build pipeline and Node/Express Ed25519 Merkle checkpoint verifier.
- **Design Thinking Beyond Screens**: Editorial framing, wayfinding, and lookbook grid work.
- **About & Downloadable CV**: Background summary and direct PDF download (`assets/Joshua-Mwendwa-CV.pdf`) linked in both the top nav and `#about`.

### Digital Products Catalog (`#products`)
- **Grouped Uniform Grids**: Separates `16:10` Software & Business Tools (`5` items) from `4:3` Digital Photography (`12` items) so card rows stay aligned across breakpoints.
- **Filtering & Sorting**:
  - Category chips with live item counts (`All (17)`, `Software (5)`, `Digital Images (12)`).
  - Photo collection sub-filters (`All Photos (12)`, `Landscapes & Sky (5)`, `Botanicals & Pollinators (7)`).
  - Sort control (`Featured order`, `Price: Low to High`, `Price: High to Low`, `Title: A–Z`).
- **Uncropped Photo Lightbox (`<dialog id="photoLightbox">`)**: Clicking or pressing `Enter`/`Space` on any Digital Image opens a soft-glass modal displaying the uncropped full image, dimensions, collection, KSh price (`KSh 250–1,000`), and a direct **License Image** button.
- **Extensible Checkout Hooks**: `PRODUCTS` items in `app.js` support `ctaLabel`, `ctaUrl` (for Paystack, Selar, Gumroad, or M-Pesa links), and `disabled` states.

### Contact, Accessibility & Resilience
- **Email & WhatsApp Delivery**: Validating `#contactForm` generates pre-filled **Send via Email** (`mutuamwendwajoshua@gmail.com`) and **Send via WhatsApp** (`+254 718 612 803`) links, preserving user edits across product switches.
- **Soft-Glass UI & Accessibility**:
  - `--soft-glass-*` tokens (`8px` blur, `115%` saturate, `rgba(255, 255, 255, 0.68)` surfaces) over an emerald/aqua-blue ambient gradient stage, with `@supports not (backdrop-filter)` fallback.
  - High-contrast emerald ink (`#062b21` on white glass), `>= 44px` tap targets, `:focus-visible` outlines, and `prefers-reduced-motion: reduce` support.
- **Network & State Handling**: Wired to `navigator.onLine` + `online`/`offline` events, alongside manual **Toggle Offline State** and **Preview Loading State** controls and automatic `.frame-fallback` error handling.

---

## Project Structure

```text
.
├── index.html                                              # Semantic HTML shell & lightbox dialog
├── styles.css                                              # Soft-glass tokens, emerald/aqua theme & responsive grid
├── app.js                                                  # Portfolio/product data, filtering, sorting, lightbox & delivery
├── assets/
│   ├── Joshua-Mwendwa-CV.pdf                               # Downloadable CV
│   └── images/
│       ├── mpesa-tracker-preview.png                       # Rendered preview of the M-Pesa workbook
│       ├── project-gems-signals.webp                       # Reference app preview for Gems Signals
│       ├── project-bowelrhythm.webp                        # Reference app preview for BowelRhythm
│       ├── project-malitrack.webp                          # Reference app preview for MaliTrack
│       └── kenya-*.jpg                                     # 12 curated Kenya nature photographs (KSh 250–1,000)
├── create_workbook.py                                      # Python generator for the M-Pesa Excel workbook
├── verify_workbook.py                                      # Verification script for the Excel workbook
├── requirements.txt                                        # Python dependencies for workbook generation
├── Small Business M-Pesa, Cash & Stock Profit Tracker.xlsx # Kenyan SME profit, M-Pesa & stock tracker
├── MPesa_Cash_Stock_Profit_Tracker_Access.md               # Customer delivery & setup guide
├── Marketing_Copy_and_WhatsApp_Scripts.md                  # Product marketing copy & WhatsApp scripts
└── README.md
```

---

## Quick Start (Local Preview)

Because `app.js` and `assets/` load cleanly over HTTP, serve the folder with any static server:

```bash
# Python 3
python -m http.server 4173 --bind 127.0.0.1
```

Or with Node.js:

```bash
npx serve .
```

Then open `http://127.0.0.1:4173/` (or `http://127.0.0.1:4173/#products` for the catalog).

---

## Customization

- **Wire Live Checkout Links**: In `app.js`, add a `ctaUrl` (e.g., Selar, Paystack, or Gumroad URL) to any entry in `PRODUCTS`. When `ctaUrl` is set, the card button links directly to checkout instead of pre-filling the inquiry form.
- **Swap Project Screenshots**: Replace `assets/images/project-*.webp` with captures from your own builds and update the `img` field in `CASE_STUDIES` and `PRODUCTS` inside `app.js`.
- **Update Contact Details**: Edit `CONTACT_EMAIL` and `WHATSAPP_NUMBER` at the top of `app.js`.

---

## Deployment

This is a static site (`index.html`, `styles.css`, `app.js`, `assets/`). Deploy directly to **GitHub Pages**, **Vercel**, **Netlify**, or **Cloudflare Pages** with no build command required (output directory: `.`).

---

## License & Author

- **Author**: Joshua Mwendwa (`mutuamwendwajoshua@gmail.com` · [GitHub](https://github.com/jayshuaz))
- **Location**: Nairobi, Kenya
