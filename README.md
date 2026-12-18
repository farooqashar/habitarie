# Habitarie

A single-page habit tracker and calorie counter. Log food and macros against a daily calorie goal and check off habits each day to build streaks.

## Features

- **Calories** – a progress ring showing calories eaten against a daily goal (default 2000 kcal, editable), turning red when you go over.
- **Macros** – protein, carbs, and fat totals with targets derived from the calorie goal (30% / 45% / 25%).
- **Food log** – add items with calories and optional protein/carbs/fat; remove items.
- **Habits** – add habits, check them off per day, and see the current streak for each.
- **Day navigation** – step back and forward between days with the ‹ Today › control.
- Starts with a few sample habits and some streak history so the page isn't empty.

Data is kept in memory only: refreshing the page resets it.

## Tech stack

Plain HTML, CSS, and vanilla JavaScript in one file (`index.html`). No build step or dependencies.

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then visit http://localhost:8000
```
