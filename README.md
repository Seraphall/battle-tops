# Battle Tops

Ready-to-deploy GitHub Pages + PWA bundle for **Battle Tops**.

## Files included
- `index.html` — self-contained game with PWA meta tags, safe-area padding, and service worker registration
- `manifest.json` — installable web app manifest (relative paths for `/<repo>/` hosting)
- `sw.js` — offline cache-first service worker
- `icon-192.png` & `icon-512.png` — custom Battle Tops app icons
- `.nojekyll` — disables Jekyll processing on GitHub Pages

## Deploy to GitHub Pages
1. Create a new public repository on GitHub (e.g. `battle-tops`).
2. Upload all files from this folder directly to the root of the `main` branch.
3. Go to **Settings → Pages → Build and deployment**.
4. Set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
5. Wait ~1–2 minutes and open `https://<your-username>.github.io/<repo-name>/`.

On mobile or desktop, open that HTTPS URL and choose **Add to Home Screen** / **Install App** to install it as a standalone PWA.
