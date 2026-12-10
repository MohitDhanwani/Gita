# Bhagavad Gita Paath — Download Page

A minimal, mobile-first download page styled to match the **Bhagavad Gita Paath** app (`#FBF9F5` warm ivory / `#B86B1D` muted saffron in light mode, `#111110` / `#DFA048` in dark mode).

## Setup the Direct APK Download

To start downloading the `.apk` directly without sending users to an Expo page:

1. **Option A (Self-hosted APK):**
   Place your built Android APK at:
   `downloads/bhagavad-gita-paath.apk`

2. **Option B (External direct APK URL):**
   If you host the `.apk` on Firebase Storage, GitHub Releases, Cloudflare R2, or S3, update `apkUrl` in `config.js` to that direct `.apk` file URL.

## Deploy

This is a static site (`index.html`, `styles.css`, `config.js`, `assets/`, `downloads/`). You can deploy the `gita-web` folder directly to Vercel, Netlify, Cloudflare Pages, GitHub Pages, or Firebase Hosting.
