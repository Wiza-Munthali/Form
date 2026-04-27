# Form — Dummy Survey Tool

A lightweight, single-page survey built with plain HTML, CSS, and JavaScript. Designed to be hosted on GitHub Pages with zero dependencies and no backend.

## What it does

Walks the user through 8 questions one at a time, then shows a thank-you screen on submission. No data is collected or sent anywhere — this is a front-end only demo.

## Questions

| # | Type | Required |
|---|------|----------|
| 1 | Name — text input | Yes |
| 2 | Email — text input with format check | Yes |
| 3 | How did you hear about us? — radio buttons | Yes |
| 4 | Feature interests — checkboxes (multi-select) | Yes |
| 5 | Overall experience — 5-star rating | Yes |
| 6 | Likelihood to recommend — 1–10 slider | Yes |
| 7 | Primary role — dropdown | Yes |
| 8 | Additional comments — textarea | No |

## Features

- **Step-by-step navigation** — one question per screen with Back/Next buttons
- **Progress bar** — fills as the user advances through the survey
- **Inline validation** — required fields show an error message if skipped
- **Keyboard support** — press Enter to advance (except on the textarea)
- **Thank-you screen** — replaces the form after the final submission
- **No dependencies** — pure HTML/CSS/JS, one file

## Project structure

```
Form/
└── index.html   # entire app — markup, styles, and script in one file
```

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under *Source*, select the `main` branch and the `/ (root)` folder.
4. Save — GitHub will publish the site at `https://<your-username>.github.io/Form/`.
