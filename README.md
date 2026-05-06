# Yuno KPI Dashboard — UX Mockups

Four interactive mockups exploring how an executive should drill from a Strategic KPI into its supporting Headline KPIs. Built as static HTML/CSS/JS so they can be hosted anywhere.

## Patterns
- **A — Cascading panels:** click strategic → headlines panel; click headline → detail panel slides next to it.
- **B — Breadcrumb panel:** single panel that replaces content on drill; breadcrumb at top for navigation.
- **C — Focus takeover:** clicking a strategic transforms the main area into a focused page; headline opens a side panel.
- **D — Inline-expand rows (recommended):** single side panel with headlines as rows; rows expand in place to reveal chart + drivers.

All four use the same sample data (`mockup-data.js`) and base styling (`mockup-shared.css`).

## Local preview
```bash
npx serve -s .
# then open http://localhost:3000/
```

## Deployment
Configured for Railway (`railway.json`). Connect this repo to a Railway project and it deploys as a static site via `npx serve -s .` on the assigned `$PORT`.

## Note on data
All numbers are illustrative — not real Yuno KPIs. The mockups exist to compare interaction patterns, not to display production data.
