# Hotel Elena — concept site (v76)

Static site. No build step, no dependencies to install.

## Deploy on Vercel (fastest)
1. vercel.com → Add New → Project → Deploy from folder (or drag this folder onto the dashboard).
2. Framework preset: **Other**. Build command: none. Output directory: `./`.
3. Deploy. Done.

Netlify works the same way: drag the folder onto app.netlify.com/drop.

## Structure
- `index.html` — the whole site (~460 KB): markup, CSS, JS, 5 languages.
- `img/` — 62 photos referenced by relative paths.
- `og.jpg` — social preview image (1200×630).

## Editing photos
Replace a file inside `img/` keeping the same filename — no HTML change needed.
Filenames say what they are: `bar-lobby.jpg`, `salon-green.jpg`, `wedding-rings.jpg`, etc.

## Notes
- Google Fonts and GSAP load from CDN, so the site needs internet (locally too).
- Weather block calls open-meteo.com — no API key.
- Analytics: set the GA4 id in `index.html` (search for `G-XXXXXXXXXX`); until then nothing is loaded and the cookie bar stays honest.
- OG/Twitter meta point to `https://elenahotel.vercel.app/` — change to the real domain after deploy.
