# Steady – Drive smooth. Score safe.

A single-file web app that scores your driving in real time using your phone's sensors.

## Features
- Live Safe Driving Score (0–100) with colour coding: **green** 80+, **yellow** 60–79, **red** below 60
- Average for the last 5 minutes and for the whole trip
- Scoring starts immediately; sensors fine-tune during the first 30 seconds
- Detects harsh braking, sudden acceleration, sharp turns and abrupt movements
- Live force meters, event feed, score chart and end-of-trip summary
- Demo mode with a simulated drive (works on any device)
- No server, no tracking: all data stays on the device

## How scoring works
Each second, the app turns braking, acceleration, cornering and jolt readings into a risk level. Crossing a threshold logs an event and drops the live score. The score then recovers gradually during smooth driving.

| Signal | Source | Event threshold |
|---|---|---|
| Harsh braking | GPS speed change | about 3.0 m/s² |
| Sudden acceleration | GPS speed change | about 2.8 m/s² |
| Sharp turn | GPS speed x heading change | about 3.0 m/s² |
| Abrupt movement | Accelerometer | calibrated per trip (min 4.5 m/s²) |

Thresholds are estimates, not calibrated against real driving data. Edit the `TH` constant in `index.html` to tune them.

## Run it
Sensors require **HTTPS** (or localhost).

**GitHub Pages:** push these files, then go to Settings → Pages → Deploy from branch → `main` / root. Open the Pages URL on your phone.

**Locally:** `python3 -m http.server 8000` and open `http://localhost:8000` (use Demo mode on desktop).

On iPhone, tap Allow when asked for Motion & Orientation access.

## Add to home screen
Open the hosted URL in Safari (iPhone) or Chrome (Android), then use Share → Add to Home Screen (or the browser menu → Install app). The icon files (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`) and `manifest.webmanifest` make Steady appear with its logo. If you saved a shortcut earlier, delete it and add it again, because phones cache the old icon.

## Safety
Mount the phone securely before driving. Never interact with the app while driving.

## License
MIT
