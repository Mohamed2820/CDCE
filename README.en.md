# CDCE

An Arabic, RTL web app (PWA) for the CDCE team: one `index.html`, a service worker
that keeps it usable offline, and an Android build produced with Capacitor.

العربية: [README.md](README.md)

- Live page: https://mohamed2820.github.io/CDCE/
- APK: **Actions** tab -> **Build APK** (manual) -> the artifact.

## Files

| File | Purpose |
|---|---|
| `index.html` | the whole app: markup, styles and logic |
| `sw.js` | service worker: network-first page with a saved copy offline; libraries, fonts and images cached and refreshed in the background |
| `manifest.webmanifest` | install metadata: name, icons, colours |
| `icon-192.png`, `icon-512.png` | icons |
| `.github/workflows/build-apk.yml` | builds the Capacitor Android APK and uploads it as an artifact |

## Requirements

- A modern browser to run it; nothing to build for the web version
- Node 20 and JDK 17 for the APK build (GitHub Actions is the easy path)

## Run locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

The service worker only runs on https or localhost.

## Build the APK

Actions -> **Build APK** -> Run workflow -> download the artifact. The workflow
creates a Capacitor project, adds Android, and builds `app-debug.apk`, which
opens the hosted page.

## Data

The app talks to Supabase directly from the browser with a **publishable** key.
That key is public by design, so the real protection is the row level security
policy on the Supabase project. Review it before relying on the app.

## Security and license

- No secret key in the repository. The committed key is a publishable key; a
  `service_role` key must never appear in a browser bundle.
- `.env.decoy` and `config/backup/*.decoy` are canary decoys: fake values from
  canarytokens.org that alert the maintainer when used.
- gitleaks runs on every push; Dependabot watches the workflow actions.
- Two-factor authentication must stay on for the GitHub account: the page is
  published under that account on GitHub Pages.
- License: proprietary, all rights reserved. See [LICENSE](LICENSE).
