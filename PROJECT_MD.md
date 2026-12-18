# emg-attendance-app

## 1. Explanation & Overview
# EMG Attendance Mini App

Static Telegram Mini App page for @EMG_Attendance_bot (hosted on GitHub Pages).
No secrets live here: the bot token and all data stay in Google Apps Script.

## 2. Project Structure
```text
emg-attendance-app/
+-- .agent/
|   +-- rules/
+-- index.html
+-- PROJECT_MD.md
+-- README.md
+-- test.html
```

## 3. Recent History & What's Done
- `07e9ebf` *(2026-12-10)* — Sync from JA-XING 2026-12-10 16:04
- `b552a50` *(2026-12-10)* — Sync from JA-XING 2026-12-10 01:31
- `516ec67` *(2026-12-07)* — docs: add PROJECT_MD.md and AI auto-sync rule
- `bb8da04` *(2026-11-03)* — Mini App: rotating staff — pick nearest allowed branch, honour branch from button
- `8e6e076` *(2026-11-01)* — Mini App: request camera only from a tap (or when already granted), one permission prompt at a time, 10s hang detection
- `1019ec9` *(2026-11-01)* — Mini App: auto check-in/out when opened from menu, device diagnostics report
- `fa40a72` *(2026-11-01)* — Mini App: tap-to-start camera/GPS, Telegram LocationManager fallback, admin geo-exempt mode
- `749984f` *(2026-11-01)* — One-tap check-in/out Mini App (index.html); camera test moved to test.html
- `b234254` *(2026-11-01)* — Camera + GPS feasibility test page for the Telegram Mini App
