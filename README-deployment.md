# Hotel Imperial — deployment notes

Built from the standard BesaWeb hotel template. Content, data, photos and SEO were replaced
with Hotel Imperial's; the design, layout and components are unchanged.

## What is done

- Vanilla HTML/CSS/JS, no framework, no build — upload as-is.
- Colour palette: **"Adriatik"** — cool coastal (near-white `#FBFCFC` ground, sea-mist section
  panels `#E9EFF1`, Adriatic teal accent `#2F7C93`, deep navy `#14384B` for CTAs / footer /
  location, brass `#9C7A3E` as the warm secondary). Set entirely via `:root` tokens in
  `css/style.css`; layout, type, components, photos, spacing and animation are the template's.
- AL / EN language switch (`js/i18n.js` + `js/script.js`), no reload, `<html lang>` updates,
  choice stored in `localStorage` (`imperial-lang`). **Albanian copy needs a native-speaker review.**
- Contact form (`send-request.php`) — server-side validation + honeypot. **E-mail delivery is
  intentionally disabled** (no mailbox yet): the form accepts input and the success message asks
  the guest to call / WhatsApp. A visible notice above the form says the same.
- WhatsApp float button + links → `+355 68 277 9002`.
- Contacts on the site: phone / WhatsApp `+355 68 277 9002`, e-mail `info@hotelimperial.al`
  (shown as a `mailto:` link in the Location section and in the JSON-LD), Facebook, Instagram.
- Google Maps embed + "Get Directions" use the coordinates `41.0872259, 19.4616216`.
- SEO: meta description, Open Graph, Twitter Card, JSON-LD `Hotel` schema, `robots.txt`,
  `sitemap.xml` — all on `https://www.hotelimperial.al/`.
- Photos: hero + intro use a facade photo supplied by the client (cropped); the rest are from the
  hotel's Booking.com gallery (≈1024 px). All mapped in `PHOTO-MANIFEST.md`.
- Header/footer logo + favicon: the client's gold crest, background removed and placed on a navy
  plate (`images/logo/imperial-logo.png`, `images/logo/favicon.png`). Source: `images/_incoming/imperial_logo.jpg`.
- Accessibility carried over from the template (skip link, `aria-current`, focus ring,
  `aria-live` form status, honeypot out of tab order).

## Open items before launch

1. **Domain** — `hotelimperial.al` is assumed. If different, update: `index.html` (canonical,
   OG `og:url` + `og:image`, `twitter:image`, JSON-LD `url` + `image`), `sitemap.xml`, `robots.txt`,
   `send-request.php` (`$from_email`).
2. **Form delivery** — `info@hotelimperial.al` is shown on the site; once that mailbox exists, set
   `$to_email = 'info@hotelimperial.al'` in `send-request.php` and confirm the host can send mail
   (or switch to SMTP/PHPMailer). Then soften `form.status.success` in `js/i18n.js` (it currently
   also asks the guest to call/WhatsApp) and the guard auto-clears once `$to_email` is set.
3. **Logo** — the client's crest is in use (extracted from a JPG onto a navy plate). A clean
   vector / transparent-PNG master from the designer would render sharper: replace
   `images/logo/imperial-logo.png` and `images/logo/favicon.png`. The crest says "IMPERIAL HOTEL";
   the site copy says "Hotel Imperial" — confirm which wording is official.
4. **Pool photo** — the site states a "seasonal outdoor pool" (a headline amenity on
   Booking/Google/Tripadvisor) but **no pool photo exists** in the hotel's own galleries. The photo
   supplied during research turned out to be the neighbouring *London Resort*'s pool (the word
   "LONDON" is tiled into it) and was **not** used. Obtain a real photo of Hotel Imperial's pool,
   or reconsider how prominently the pool is featured.
5. **Sample / unconfirmed data** (placeholders — confirm with the hotel):
   - Postal code `2503` (Google) vs `2510` (Tripadvisor) — used `2503`.
   - Check-in `14:00` / check-out `11:00` — Booking shows `11:00` / `10:00`; standard values used.
   - Room count 16 (Tripadvisor) vs 17 (Booking) — no hard number shown on the site.
   - Room type names/sizes/capacities — the 4 cards (Double / Twin / Family / Sea View) are a
     reasonable mix; the site says details are confirmed at booking.
   - Airport transfer listed as available (Tripadvisor) — free vs paid not confirmed.
   - Beach service (loungers/parasols) — Spille beach is public; wording kept general.
   - Beach photos may pre-date the 2024–25 renovation — confirm they are still representative.
6. **WhatsApp** — confirm `+355 68 277 9002` is reachable on WhatsApp (used for the float button,
   contact link and form fallback).
7. **Reviews** — 3 real guest quotes are shown (Booking.com + Tripadvisor). Swap/extend with the
   hotel's preferred testimonials if desired. Aggregate rating in JSON-LD is Google's 4.1 (64).
8. **Photos** — replace Booking-sourced images with hotel originals (higher resolution). A wider,
   straight-on daytime exterior would improve the hero. Drop originals into `images/_incoming/`.
   The client's facade source is at `images/_incoming/imperial-facade.jpg`.

## Ratings on record (2026-08-29, for reference)

Google 4.1 / 5 (64) · Booking.com 7.9 / 10 (14) · Tripadvisor 3.7 / 5 (3) · Facebook 100 % recommend.

## Structure

```
index.html
send-request.php
robots.txt
sitemap.xml
css/style.css
js/script.js
js/i18n.js
images/...
_research/            — HOTEL-DATA-SHEET.md, PHOTO-MANIFEST.md, FILES-TO-CHANGE.md, reference photos
```
