# Note 3 — Smartboard (installable web app)

Files: `index.html` (the whole app) · `manifest.webmanifest` · `sw.js` (offline) · `icons/`

## Test on your computer
Service workers need http(s) or localhost (double-clicking the file is not enough):
    cd smartboard-website
    python3 -m http.server 8000      # then open http://localhost:8000

## Put it online (free, pick one — all give HTTPS)
- **Netlify Drop**: go to app.netlify.com/drop, drag this whole folder in. Done.
- **Cloudflare Pages**: Workers & Pages → Create → Upload assets → upload folder.
- **GitHub Pages**: new repo → upload these files → Settings → Pages → Deploy from branch `main` / root.
- **Vercel**: `npx vercel` inside this folder.

## Install as an app
- Chrome / Edge (PC, Android): open the site → click the **Install** icon in the address bar (or menu → Install app).
- iPhone / iPad (Safari): Share → **Add to Home Screen**.
It then opens full-screen with its own icon and works offline after the first visit.

## Updating later
Replace `index.html`, then change `VERSION` in `sw.js` (e.g. `smartboard-v2`) so devices fetch the new copy.
