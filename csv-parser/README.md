# Student Survey Analytics Dashboard

A dependency-free, interactive dashboard for `Class survey.csv`.

## Run

Open `index.html` directly in a modern browser, or serve the folder locally:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- Live KPIs for responses, sleep, screen time, and AI adoption
- Section, AI usage, drink, and full-text filters
- Interactive charts for sections, habits, AI usage, and favorite singers
- Sortable, paginated response table
- CSV upload for replacing the active dataset
- Filtered CSV export
- Responsive layout and light/dark themes

The browser-ready dataset is stored in `survey-data.js`, generated from
`Class survey.csv`. Uploading a CSV replaces the in-memory dataset without
modifying the source file.
