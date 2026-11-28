# StudyTrack

A clean, academic-themed study planner for university students. Track daily tasks, classes, and study sessions with progress tracking and streaks — all stored locally in your browser.

## Features

- **Today view** — See your daily tasks and check them off as you complete them
- **Task management** — Add tasks with course, time, goals, and units
- **Progress tracking** — Completion percentage, day streaks, and per-course progress
- **Course colors** — Each course gets a consistent color across your planner
- **Local-first** — Your data stays in this browser. No account required.
- **Dark mode** — Toggle between light and dark academic themes
- **PWA ready** — Install as an app on your phone or laptop

## Run it

### Laptop
Double-click **Run Daily Targets.bat** (Windows) or run:

```bash
python serve-local.py --open
```

Then open `http://127.0.0.1:8765/`

### Phone (same Wi-Fi)
Run `python serve-local.py --lan` on your laptop, then open the printed LAN address on your phone.

## Data

All data is saved to your browser's local storage. Use your browser's export/backup if you want to move data between devices. There is no backend or cloud sync by default.

## Files

- `index.html` — The complete app (HTML, CSS, and JavaScript in one file)
- `manifest.json` — PWA manifest
- `icons/` — App icons
- `serve-local.py` — Local development server