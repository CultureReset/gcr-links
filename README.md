# gcr-links

**What it is.** A static HTML/JS front end for Gulf Coast Radar (GCR) and CyberCheck, copied at its state of 21-22 May 2026. It also carries a large pile of sales and planning material. **What it does.** Business link cards, QR menus, daily-menu editors, booking pages (boats, charters, photographers), reviews, ride requests, a directory and search, plus the owner dashboard and an admin editor that read and write the same data through the GCR API and Supabase. **Status: snapshot, superseded.** Nothing builds or runs from here; the pages call live Vercel hosts. Ten HTML files are empty (0 bytes), and four of those are targets of routes in `vercel.json`.

## Where it fits

It is the visitor and business front end of the public guide (GCR) and the private business network (CyberCheck), from before the current GCR repos. Business data comes from the GCR API (`gcr-api-gules.vercel.app` in the pages) and a Supabase project used straight from the browser. The sibling `cybercheck-links-` has the same page set at another point in time, and the README of this repo already named `gcr-unified` and `gcr-api-clean` as replacements. It does not touch the box, approvals or Jarvis.

## How it works

1. Every page is a standalone HTML file with its own inline script. There is no framework and no build step. Vercel serves the folder; `vercel.json` rewrites clean URLs: `/:slug/menu` to `qr-menu.html`, `/:slug/menu-photo` to `mobile_menu_with_photos.html`, `/:slug/home` to `mobile_restaurant_homepage.html`, `/:slug/links` to `links-page.html`, `/:slug/edit` to `restaurant-editor.html`, `/update/:token` to `menu-editor-clean.html`, `/:slug/book`, `/:slug/charter`, `/:slug/rent` to the booking pages, plus `/reviews/:site_id`, `/rides`, `/rides/join`, `/search`, `/directory` and `/card`.
2. Public pages fetch from the GCR API: `/api/gcr/entity/<slug>` and `/api/gcr/entities` (links page, QR menu, directory, business list), `/api/reviews/request|submit|public/...` (review pages), `/api/rides/request`, `/api/availability/search` (search), `/api/photographer/*` and `/api/stripe/public-key` (photographer booking), `/api/qr/partner-portal/...` (partner portal), `/api/gcr/nfc-card-lead` (the digital card).
3. Menu update flow: `directory.html` and `businesses.html` call `/api/update/generate` and `/api/update/send-sms` to text a business a link; the owner opens `/update/<token>` (a menu editor page) and edits the day's menu.
4. The owner dashboard (`dashboard.html` with `js/`) signs in with Supabase (`js/supabase-client.js`, `js/auth.js`, `login.html`, `reset-password.html`) and reads and writes tables directly from the browser with `supabase.from(...)`: `businesses`, `site_content`, `site_pages`, `menu_items`, `specials`, `bookings`, `customers`, `coupons`, `reviews`, `faqs`, `media`, `staff`, `fleet_items`, `rental_*`, `waitlist`, `orders`, `seo_meta_tags` and others. `js/router.js` switches sections by URL hash; `js/module-loader.js` shows or hides sections by business type (core, rental, restaurant, salon, shop, service). There is one JS file per section (inventory, bookings, availability, coupons, messaging, publish, domain, billing, theme and so on).
5. `admin-editor.html` (568 KB, the biggest file) is the platform admin: businesses, GCR entities and page sections, events, specials, coupons, bulk upload, QR menus, sales pages, users, API keys, AI and RAG settings, AR hunts, all through `/api/admin/...` on the GCR API.
6. Sales pages load their text from `/api/gcr/sales-page/<id>` via `js/sales-config.js` and fall back to built-in defaults if the API is down.

## What's inside

| Path | Contents |
|---|---|
| `index.html`, `gcr.html`, `platform.html`, `gcr-for-business 4.html`, `artists.html`, `booking.html` | Marketing and landing pages (CyberCheck, GCR, aWavegent booking, artist platform). |
| `card.html`, `links-page.html`, `q.html`, `qr-menu-simple.html`, `mobile_restaurant_homepage.html`, `menu-old.html` | Public business pages: digital card, link page, QR menu, mobile home. |
| `*-booking.html` | `boat-rental-booking.html`, `photographer-booking.html` (working); `charter-booking.html` is empty. |
| `menu-editor*.html`, `restaurant-editor.html`, `simple-*editor.html`, `simple-edit.html`, `daily-menu*.html`, `daily-items.html`, `menu-setup.html`, `menu-update*.html`, `admin-menu-editors.html` | Many variants of the menu and daily-update editors. |
| `dashboard.html`, `admin-editor.html`, `login.html`, `reset-password.html`, `partner-portal.html`, `taxi-dashboard.html` (empty) | Owner dashboard, admin, sign-in, partners. |
| `directory.html`, `businesses.html`, `search.html`, `review*.html`, `rides.html` | Directory, search, reviews, ride request. |
| `automations.html`, `charter-booking.html`, `menu-updates.html`, `mobile_menu_with_photos.html`, `onboarding.html`, `qr-menu.html`, `reviews.html`, `rides-for-business.html`, `signup.html`, `taxi-dashboard.html` | Empty files (0 bytes). |
| `js/` | 55 scripts: one per dashboard section, plus `supabase-client.js`, `auth.js`, `oauth.js` (Stripe Connect), `csv-import-*`, `ai-assistant.js`, `ar-hunt-manager.js` (AR treasure hunts), `ride-request-widget.js`, `review-consent-widget.js`, and vendored libraries (`dayjs`, `flatpickr`, `fullcalendar`, `swiper`, `choices`, `pikaday`, `signature_pad`). |
| `css/` | 8 style sheets (dashboard, sales, AI assistant, analytics, vendored widgets). |
| `components/` | 16 embeddable HTML widgets: menu with or without images, specials, happy hour, events, booking, artist schedule, plus wrappers that point at open-source tools (Cal.com, Alf.io, Castopod, Easy!Appointments, Frappe restaurant module, Open Food Network, Open Loyalty, Rallly, a table-reservation alternative). `shared.html` holds the common styles. |
| `templates.json` | Page templates (for example "dark-photo-menu") mapped to a file, a route and the business types they suit. |
| `wp-plugin/` | `cybercheck-consent`: a WordPress plugin (PHP, plus a zip) that adds an SMS review-consent widget by shortcode and on WooCommerce thank-you pages, with a Site ID setting. |
| `sales /` and `sales /Plans /` | Sales pages (CyberCheck and aWavegent restaurant, artist, charter, activity, pricing, proof and lead-form pages, many numbered duplicates), pitch decks (pptx), white papers and a provisional patent draft (docx, pdf), real-data seed files for four businesses (`.json` and `.sql`), pasted chat transcripts (`text.txt`, `texts.txt`, `Text 2.txt`, `Launching .txt`, `Launch gcr .txt`) and `awavegent/` examples. |
| `PLAN /`, `sales /*.PNG`, `img/`, `IMG_1007.jpg` | About 48 images and screenshots with camera or UUID names (no descriptive names); logos in `img/`. |
| `untitled folder/` | Nine more landing-page drafts and copies. |
| `menu-editor.html.backup`, `.DS_Store` files | Leftovers from the original Mac folder. |
| `vercel.json` | The URL rewrites listed above. |

## Run / deploy

- No package manager or build. Open any page from a static server (`python3 -m http.server`) or deploy the folder to Vercel; pages need the live API and Supabase hosts to show data.
- Hosts referenced in the code: `gcr-api-gules.vercel.app` (API, 41 uses), `cybercheck-links.vercel.app`, `cybercheck-login.vercel.app`, `gcr-rosy.vercel.app`, `circle-boats-main-.vercel.app`, `launching-gcr.vercel.app`, and two Supabase projects. No env vars are used; everything is hard-coded in the files.
- Not run or tested here.

## Last month

Two commits on 2026-11-11, both "docs: add a clear README of what this repo is and how it works" (README only). Before that the history has just two commits from May 2026: 2026-05-21 "initial commit" and 2026-05-22 "fix: point all API calls to gcr-api-gules.vercel.app". The other branch, `claude/repo-code-analysis-y4n1k7`, adds one README commit (2026-09-30); not merged.

## Gaps and risks

- Credentials in the browser code. Supabase anon (public-role) JWT keys are committed in `js/supabase-client.js`, `dashboard.html`, `reset-password.html` and `sales /index 2.html`; a Stripe test publishable key is in `dashboard.html`. Those are public-role keys by design, so safety depends entirely on Supabase row-level security, which cannot be checked here. `admin-editor.html` has input fields for a Stripe secret key and API keys, but no values.
- The browser talks to Supabase directly for almost every table, so access control lives in the database, not in this repo.
- Ten empty HTML files; `vercel.json` routes `/:slug/menu`, `/:slug/menu-photo`, `/:slug/charter` and `/rides/join` to empty ones, so those URLs would show blank pages.
- Heavy duplication: many menu-editor variants, numbered copies ("2", "3", "v2", "copy") of sales pages, and an older `menu-old.html`.
- The sales folder holds real business seed data (phone numbers and addresses of local businesses), a provisional patent draft, investor papers and long pasted AI chat transcripts that include a few email addresses and phone numbers. Check before making this repo public.
- Hard-coded demo values: sample customers in `js/reviews.js`, a person's name on `card.html`.
- 1.4 MB of HTML in `admin-editor.html` and `dashboard.html` combined with inline scripts makes it hard to maintain; replaced by `gcr-unified` and `gcr-api-clean`.
