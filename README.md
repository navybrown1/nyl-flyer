NYL Flyer
=========

A clean, mobile‑first static flyer showing how New York Life helps families. Built as a single‑page site with minimal, accessible HTML/CSS.

Files
-----
- `index.html`: Main flyer page with hero, benefits, and contact.
- `styles.css`: Responsive styles, mobile‑first.
- `assets/logo.avif`: Local approved New York Life logo (not included here by the template—use your local file).

Local Development
-----------------
1) Ensure the logo exists at `assets/logo.avif`.
2) Open `index.html` directly in a browser, or serve locally:
   - Python: `python3 -m http.server 8080`
   - Node (if installed): `npx serve .`

Editing Content
---------------
- Headline: update in `index.html` inside the `<header class="hero">` section.
- Benefit bullets: edit the three `.card` items under the `benefits` section.
- Contact/CTA: update the phone/email in the `why` section and CTA links:
  - Call button uses `tel:+1-555-555-5555`
  - Schedule button uses `mailto:me@example.com?subject=Consultation`
- Compliance footer: replace `SMRU #[TBD]` and `Exp. [MM/DD/YYYY]` with current values.

Deployment (GitHub Pages)
-------------------------
This repo is intended to deploy from the `main` branch root (`/`). After changes:

1) Commit changes:
   - `git add -A && git commit -m "Update flyer content"`
2) Push to GitHub:
   - `git push origin main`
3) GitHub Pages will serve at `https://<username>.github.io/nyl-flyer/` once enabled.

Notes
-----
- Images: keep the AVIF logo small for quick loads. You can add PNG/SVG fallbacks if needed.
- Accessibility: headings are structured; ensure link text remains descriptive.
- Performance: minimal CSS, one request. Avoid heavy assets.

