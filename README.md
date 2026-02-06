# Royal Motor Toolbox (Merged)

This repo merges your 3 tools into **one app shell** while keeping each tool's **logic unchanged** by keeping them as separate pages:

- `apps/loan/index.html`
- `apps/tradein/index.html`
- `apps/sales/index.html`

The launcher is `index.html` at the repo root.

## Deploy on GitHub Pages (fastest)
1. Push this folder to a GitHub repo.
2. Repo Settings → Pages
3. Source: `Deploy from a branch`
4. Branch: `main` (or `master`) / Folder: `/ (root)`
5. Save.

Open: `https://<your-username>.github.io/<repo-name>/`

## Install as an App (PWA)
On mobile Safari/Chrome:
- Open the site
- Share → **Add to Home Screen**
Each tool page includes its own PWA manifest + service worker for offline caching.

## Optional: Turn into an Android APK (Capacitor)
If you want a true APK:
1. Install Node.js + Android Studio
2. In the repo folder:
   ```bash
   npm init -y
   npm i -D @capacitor/cli
   npm i @capacitor/core
   npx cap init "Royal Motor Toolbox" "com.royalmotor.toolbox" --web-dir .
   npx cap add android
   npx cap copy
   npx cap open android
   ```
3. Build APK in Android Studio.

> Note: This keeps your web files exactly the same; Capacitor just wraps them.
