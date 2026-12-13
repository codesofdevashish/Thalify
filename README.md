# Thalify — calories, macros & workouts

© 2026 Devashish Prakash Singh. All rights reserved (see LICENSE).

Thalify is an installable web app (a PWA). It works on Android, iPhone and
desktop, offline, with no app store. Data is saved on each person's own device.

## Files
- `index.html` — the whole app
- `manifest.webmanifest` — app name, icons and colours used when installing
- `sw.js` — makes it work offline
- `icons/` — app icons (Android, iPhone, maskable)
- `LICENSE` — your all-rights-reserved notice

## Put it online for free (GitHub Pages, about 10 minutes)
1. Sign in at github.com and click **New repository**. Name it `thalify`.
2. Click **uploading an existing file**, drag in everything from this folder
   (keep the `icons` folder), and click **Commit changes**.
3. Open **Settings → Pages**. Under *Build and deployment*, set Source to
   **Deploy from a branch**, Branch **main**, folder **/ (root)**, and Save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/thalify/`.

Note: on a free GitHub account the repository must be **public** for Pages to
work, so people can see the code. Your copyright still applies, but if you want
the code hidden, use a **private** repo with Cloudflare Pages or Netlify
(both free) instead — connect the repo and deploy with no build command.

## Use your own domain later (e.g. thalify.app)
Buy the domain, then in **Settings → Pages → Custom domain** enter it and add the
DNS records GitHub shows you. HTTPS is switched on automatically.

## How people install it
- **Android (Chrome):** open the link → tap **Install app** in the header,
  or ⋮ menu → **Install app / Add to Home screen**.
- **iPhone (Safari):** open the link → Share ⬆ → **Add to Home Screen**.

## Updating the app
Upload the new `index.html`. If you change any other file, also change
`thalify-v2` to `thalify-v3` in `sw.js` so phones fetch the new version.

## Backups
In the app: **👤 Me → Copy backup / Restore from backup**. Each phone keeps its
own data until you add a sync backend (e.g. Firebase or Supabase).

## Privacy
Thalify has no AI, no accounts, no ads, no payments and no tracking. Everything
a person logs stays in their own browser on their own device. The only thing
loaded from the internet is the Google Fonts typeface; the app falls back to
the phone's built-in font when offline.
