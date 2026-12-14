# How to Build & Install the DM Android APK (Phones & Tablets)

No computer is needed—everything runs directly on GitHub or in your phone browser.

## Method A: Automatic `.apk` via GitHub Actions (Recommended)

1. Unzip **`dm_android_apk_kit.zip`** on your phone (using Files by Google or ZArchiver).
2. Upload all files to the root of your GitHub repository (keeping `.github/workflows/build-apk.yml` inside `.github/workflows/`):
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `package.json`
   - `capacitor.config.json`
   - `.github/workflows/build-apk.yml`
3. Open your GitHub repo in Chrome and tap the **Actions** tab.
4. Select **Build DM Android APK** (it starts automatically on upload, or tap **Run workflow**).
5. Wait ~2–3 minutes until the green checkmark appears, tap the completed run, and download **DM-Android-APK** under **Artifacts**.
6. Unzip the downloaded artifact to get `app-debug.apk`, tap it on your Android phone or tablet, and allow **Install unknown apps** if prompted.

> **Tip:** Every time you update `index.html` in GitHub later, GitHub Actions will automatically compile a fresh APK for you.

---

## Method B: Instant `.apk` via PWABuilder (Alternative)

1. Upload `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, and `icon-512.png` to your GitHub Pages repository.
2. Open **https://www.pwabuilder.com/** in Chrome on your phone and enter your GitHub Pages URL.
3. Tap **Package for Stores → Android → Generate Package** and download the `.apk` file.
4. Tap the downloaded `.apk` to install on your Android phone or tablet.
