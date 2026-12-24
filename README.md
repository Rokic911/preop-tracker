# PreOp Tracker 3.0 Beta 1

## Visual continuity
This build intentionally preserves the 2.2 visual identity, avatar, images, navigation, calendar, journal, progress, exercise atlas and blue coach design.

## Changes
- Coach analyses up to the last five completed workouts, not only the latest entry.
- Coach displays averages for RPE, post-workout pain, swelling and recorded fatigue, plus missing 24-hour follow-ups.
- Workout journal adds optional fatigue, sleep quality, next-day pain and next-day swelling fields.
- Worsening pain/swelling, high RPE (8+) or high recorded fatigue pause progression.
- Exercise suggestions remain limited to explicitly clinician-cleared exercises and never automatically increase weight.
- CSV export includes the new recovery fields.
- Existing localStorage key `preop-v1` is unchanged. Existing workouts, events and settings are retained; new fields are optional.

## Important
This is a local, rule-based tracking aid, not an AI medical system or a substitute for clinician guidance. Do not mark an exercise as cleared unless a clinician approved that exact exercise and position. Next-day fields should be entered by editing the workout record after approximately 24 hours.

## Deployment
Back up the current app data before deployment. Replace the repository files with the contents of this folder at the repository root. The service-worker cache name is bumped to force the new assets to load.
