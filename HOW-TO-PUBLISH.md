# FUZZ — How to put it on your phone

This `FUZZ-app` folder is now a complete installable web app (PWA). It contains:

- `index.html` — the app
- `manifest.webmanifest` — app name, icon, colors
- `sw.js` — makes it work offline
- `icon-*.png` — the app icons

You just need to put the folder on the web (free), then "install" it from your phone's browser.

---

## Step 1 — Host it free (pick one)

> **Important:** the app must be served over **https** for offline + install to work. All three options below do that automatically. Opening `index.html` directly from your files (a `file://` address) will *not* enable installing.

### Easiest: Netlify Drop (no account needed to try)
1. Go to **https://app.netlify.com/drop**
2. Drag the whole **`FUZZ-app` folder** onto the page.
3. It gives you a live link like `https://your-name.netlify.app` in a few seconds. Done.

### Also great: Cloudflare Pages or GitHub Pages
- **Cloudflare Pages:** create a free account → "Upload assets" → drop the folder.
- **GitHub Pages:** create a repo, upload the folder's contents, enable Pages in Settings.

All of these are free and give you an https link.

---

## Step 2 — Install it on your phone

Open the live link in your phone browser, then:

**iPhone (Safari):**
1. Tap the **Share** button (the square with an arrow).
2. Scroll down → **Add to Home Screen** → **Add**.
3. FUZZ now has its own icon and opens fullscreen, no browser bars.

**Android (Chrome):**
1. Tap the **⋮** menu (top right).
2. Tap **Install app** (or **Add to Home screen**).
3. Confirm. It lands on your home screen like a normal app.

After the first open it also works **offline**.

---

## Updating later
When you change the app, re-upload the folder to the same host. To force phones to pull the new version, bump the cache name in `sw.js` (`fuzz-v1` → `fuzz-v2`).

## Want it in the App Store / Play Store instead?
That's the next step up — wrapping this same code with **Capacitor**. It needs a Mac + Xcode for iOS, an Apple Developer account ($99/yr), and a Google Play account ($25 once). Ask me and I'll walk you through it.
