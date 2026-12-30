# Plating Toolkit

A single-file, offline web app for metal finishing work: plating time and metal consumption, silver and tin bath references, the tests and standards, a quiz, the 12-week line plan, and production and quality logs.

It is one HTML file. No build step, no dependencies, no server, no network calls.

## What is inside

| Section | What it does |
| --- | --- |
| **Calculators** | Plating time from the Faraday law, metal consumption per part and per batch, drag-out cost, bath make-up and salt quantity, thickness conversion (µm, mil, g/m², mm). |
| **Reference** | Silver and tin bath compositions and operating ranges, coating thickness by function, acceptance limits, bath control ranges, the test list with standard numbers, Hull cell settings, constants, the defect-to-first-check table, and the seven-step complaint routine. |
| **Quiz** | 31 multiple-choice questions with immediate feedback, an explanation for each answer, a score at the end and a review of the ones missed. Progress is kept. |
| **Plan** | The 12-week plan: each week has a goal, three tasks and a number to present. Ticks are saved. |
| **Production** | OEE, capacity and line balancing, Cp and Cpk from pasted readings, DPMO to sigma level, cost of quality, a defect log, an NCR log, and a Pareto built from the defect log. |
| **Log** | A shift log for bath analysis: date, bath, pH, metal concentration, addition, free cyanide or acid, notes. Exportable as CSV. |

## Offline and private

- No network requests of any kind: no CDN, no web fonts, no analytics, no images fetched. The file works in airplane mode.
- All data stays in the browser's local storage on the device that opens it. Nothing is sent anywhere.
- A backup button exports every log, the plan ticks and the quiz result as one JSON file; the import restores it after showing what it will replace.
- Clearing the browser's site data deletes everything, so keep a backup.

## Opening it

1. Save `index.html` to the phone or computer.
2. Open it in Chrome (or any modern browser).
3. On Android, use the browser menu and choose **Add to Home screen** so it opens like an app.

## Language and theme

A control in the header switches the whole interface between Arabic (RTL) and English (LTR); the choice is remembered. A second control switches light and dark themes; the first launch follows the device setting.

## Content

The technical content follows the author's own reference book on ISO 9001, Lean Six Sigma and metal finishing: bath parameters, thickness ranges, standards and worked examples are taken from it, and the app repeats the book's own worked examples so the numbers can be checked by hand.

## Technical notes

- One file: inline CSS and inline JavaScript, no external assets.
- No framework and no build tools; plain HTML, CSS and JavaScript.
- Numbers use tabular lining figures so columns align.

## Author

Ahmed Mohammed Magdy

## Licence

MIT. See [LICENSE](LICENSE).
