# Habits — Weekly Tracker

A single-page habit tracker with weekly grid, streaks, and full persistence.

## How to Run

**No build step. No dependencies. One file.**

```bash
# Option 1 — just open it
open index.html   # macOS
start index.html  # Windows

# Option 2 — local server (recommended, avoids browser file:// quirks)
npx serve .
# then visit http://localhost:3000

# Option 3 — Python
python3 -m http.server 8080
# then visit http://localhost:8080
```

That's it. No npm install, no Node version fussing, no build pipeline.

## Stack

Vanilla HTML/CSS/JavaScript — single `index.html` file.  
Data persists via `localStorage`.

## Features

- Add, rename (click name), and delete habits
- Weekly grid with today's column highlighted
- Toggle checkmarks per day (past + today only; future locked)
- Streak counter per habit (consecutive days up to today)
- Week navigation (prev/next/back to today)
- Historical weeks preserve their checkmarks
- Empty state for first-time users
- Toast notifications for milestone streaks (7, 14, 21…)
- Fully responsive (360px → 1440px+)
- Keyboard accessible (tab, enter, space, escape)
