# Development Log

This file records what changed in each work session, why the change was made, how it works, and what remains to do. Add a dated entry whenever a day's work is finished.

## 2026-12-15 — Workspace, habits, and activity tracking

### Completed

- Replaced the Workspace shortcut that opened Dashboard with a dedicated Workspace view.
- Built a weekly Habit Tracker with check-ins by day, flexible weekly targets, category, progress summary, and streak display.
- Changed habit creation and editing to use a dialog form so it remains open until the user saves or cancels. Habit records are stored in localStorage.
- Added an optional cover image picker. The image is resized and stored in this browser's localStorage; it is not uploaded to a server.
- Added create, edit, and remove controls for personal books and films. Existing sample titles remain available, and saved reading/watch lists continue to work.
- Added training plans with focus, weekly frequency, and notes. Plans can be edited or removed.
- Added remove controls for logged runs and strength sessions.
- Added GPX and TCX run import. The browser reads track timestamps and distance locally; supported data stays on this device.
- Updated mobile, top navigation, and the corner menu so Workspace opens the separate view.
- Added this development log and documented the local-first data behavior.

### Strava API research

- Strava provides a V3 API. OAuth `activity:read` / `activity:read_all` scopes allow reading activities; `activity:write` allows manual activity creation and file uploads.
- Strava's token exchange requires a client secret. This project has no backend, so direct account authorization should wait until a small server can protect the secret and refresh tokens.
- For now, users can manually log runs or import a Strava-exported GPX/TCX file. The API also accepts FIT, TCX, and GPX uploads.

### Verification and publishing

- Ran `node --check` on the modified JavaScript files; all passed.
- Pushed code to the public GitHub repository on `main` in commit `e2360e6` (`Make Workspace and activity tracking manageable`).

### Follow-up

- When Strava direct sync is wanted, register a Strava API app and add a minimal server-side OAuth/token exchange flow. Do not put the Strava client secret in browser JavaScript.
- Continue adding a dated section here at the end of each day's work.

## 2026-12-15 — Repository publishing and corner navigation

- Split the app into focused CSS and JavaScript files and corrected the top-left corner menu behavior.
- Removed the text badge from the menu trigger; kept the white corner menu independent from section palettes.
- Made its three shortcuts open Learning Tracker, Dashboard, and Workspace, with keyboard dismissal and outside-click closing.
- Created the public repository `hasanbld/personal-learning-hub` and pushed the initial version in commit `8452e35`.
- Added the first dedicated Workspace page and weekly habit tracking in commit `0703500`.
- Latest source-of-truth commit at the end of this entry: `e2360e6`.
