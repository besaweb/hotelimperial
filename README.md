# Hotel Imperial

Website for **Hotel Imperial** — Spille, Albania.

Static site (vanilla HTML/CSS/JS) + PHP contact-form handler. No build step.
Built from the standard BesaWeb hotel template; it does not share a repository or
deployment with any other BesaWeb site.

## Structure

The site lives in the repository root (whole repo = web document root).

```
index.html
send-request.php   — "Request Your Stay" form handler (e-mail delivery not configured yet)
css/style.css
js/script.js        — navigation, scroll-reveal, mobile menu, AJAX form, language switch
js/i18n.js          — AL / EN dictionaries
images/             — Hotel Imperial photos (see PHOTO-MANIFEST.md)
robots.txt, sitemap.xml
.nojekyll           — disables Jekyll on GitHub Pages
README-deployment.md — pre-launch checklist / open items
.claude/launch.json  — local dev server (http://localhost:8937)
_research/           — source research: HOTEL-DATA-SHEET.md, PHOTO-MANIFEST.md, reference photos
```

`images/_incoming/` is for the client's raw photo drop and is git-ignored.

## Local preview

```bash
python -m http.server 8937
```

(the form needs PHP hosting; locally use `php -S localhost:8937`)

## Languages

EN + AL (Albanian, `sq`), AL default. Switch is remembered in `localStorage` (`imperial-lang`).

## Colours

"Adriatik" palette — cool coastal. All colours are `:root` custom properties at the top of
`css/style.css` (`--bg`, `--bg-alt`, `--text`, `--accent`, `--accent-deep`, `--olive`, `--line`).
Swap those nine values to re-theme; nothing else depends on a hard-coded palette colour.
Albanian copy was written for this build and should be checked by a native speaker before launch.

## Deployment

- Domain (assumed): `https://www.hotelimperial.al/` — set in canonical, Open Graph, JSON-LD,
  `robots.txt` and `sitemap.xml`. Update everywhere if the domain differs.
- PHP hosting required for the contact form (GitHub Pages will serve the site but not the form).

See [README-deployment.md](README-deployment.md) for the full list of open items.
