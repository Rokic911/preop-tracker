# PreOp Tracker PWA — v1.0

A bilingual (Croatian/English), responsive installable web app for personal workout logging.

## Run locally on Windows
1. Extract the ZIP.
2. Open the extracted folder in VS Code (optional).
3. For testing, use a local static server. With Python installed:
   `py -m http.server 8000`
4. Open `http://localhost:8000` in your browser.

For installation on an iPhone, the app must be served from a secure HTTPS address. `localhost` on the Windows laptop is not enough for the iPhone.

## Publish so the iPhone can install it
Host the folder on a static HTTPS host such as GitHub Pages, Netlify, or Cloudflare Pages. Upload the contents of this folder (not the ZIP) as a static site. Then on iPhone Safari:
1. Open the HTTPS site.
2. Tap Share.
3. Choose “Add to Home Screen”.
4. Confirm Add.

## Data
Workout entries are stored in browser localStorage on that device. Use Settings → Download backup regularly. Restoring a backup replaces the current local app data. CSV export is available from Progress.

## Important
This app is a logging tool, not medical advice or a prescription. Do not treat its sample fields or workout entries as approval for any exercise. Get clinician clearance for foot/ankle loading and stationary-bike use. No cloud sync is included in v1.0; data does not automatically transfer between laptop and iPhone.
