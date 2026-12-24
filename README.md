# PreOp Tracker 2.0

Bilingual Croatian/English installable PWA. Existing v1 workout data is preserved by continuing to use the `preop-v1` localStorage key. The first launch will add an empty calendar event list without replacing existing workouts.

## Version 2 features
- Existing workout diary, pain/swelling/RPE and kettlebell tracking
- In-app monthly calendar with editable reminders/events
- Progress charts for RPE, post-workout pain and swelling
- PDF export through the browser print dialog (choose **Save as PDF**)
- CSV export and JSON backup/restore
- Exercise atlas with schematic illustrations, search and categories
- Croatian/English, light/dark/system appearance
- Offline cache and Add to Home Screen support

## Important notification limitation
The app can request browser notification permission, but actual scheduled push notifications while the app is closed are **not enabled in this static build**. GitHub Pages is static hosting and does not provide a push delivery backend. To enable reliable push, connect a push provider/service (for example OneSignal or a self-hosted Web Push backend), configure its application keys and subscription endpoint, and test on the installed iPhone PWA. The permission button alone does not create a working push reminder system.

## Publish on GitHub Pages
Upload all files from this folder to the root of the existing `preop-tracker` repository, replacing the v1 files. Keep the repository static; do not put workout backups or private health notes in GitHub. GitHub Pages should remain configured as `Deploy from a branch` → `main` → `/(root)`.

After GitHub Pages finishes deploying, open the site on iPhone in Safari, tap Share → Add to Home Screen. Open the installed app once while online so it can cache the latest version.

## Data and medical safety
Workout records and calendar events are stored only in this browser/device. JSON backups are required before changing devices or clearing browser data. The atlas is a reference catalogue, not a prescription or medical clearance. Any exercise involving the foot/ankle or stationary bike requires explicit approval from the treating clinician/physiotherapist. Stop if pain or swelling worsens.


## Version 2.1 – Coach Mode
- Added a cartoon coach dashboard with conservative progression suggestions based on logged sessions.
- Exercise entries include an explicit clinician-clearance checkbox. The coach only analyzes exercises marked as cleared.
- Progression is limited to one additional rep per set up to 12 reps; it never automatically increases kettlebell weight.
- Pain, swelling, or high RPE signals suppress progression. This is a logging aid, not medical advice or a rehabilitation prescription.
- Existing `preop-v1` localStorage key is retained for data continuity. Export a JSON backup before updating.


## Version 2.2 – Coach fix
- Coach analysis now runs on page render and when the refresh button is pressed.
- Exercise entries include an explicit clinician-clearance checkbox; only marked exercises can appear in the coach suggestion.
- Existing localStorage key `preop-v1` is unchanged. Existing workouts and reminders are not cleared.
- Coach suggestions are conservative and do not replace medical clearance.
