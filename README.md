# Plating Toolkit

A single-file, offline web app for metal finishing work: a defect guide that tells you what to check first, plating and lab calculators, silver and tin bath references, bath trend charts from the shift log, flashcards, a quiz, the 12-week line plan, and production and quality logs.

It is one HTML file. No build step, no dependencies, no server, no network calls. The header of the app carries the author's name.

## What is inside

| Section | What it does |
| --- | --- |
| **Calculators** | Plating time from the Faraday law with metal presets, metal consumption per part and per batch, drag-out cost, bath make-up and the salt quantity, thickness conversion between µm, mil, g/m² and mm. |
| **References** | Silver and tin bath compositions and operating ranges, coating thickness by function, acceptance limits, bath control ranges, the test list with standard numbers, Hull cell settings, constants, the defect to first check table, and the seven step complaint routine. |
| **Defect guide** | Fourteen defects, from poor adhesion to a low paint film. Tap one and it gives what it looks like, the likely causes in order, the first thing to check, the action, and the part of the line it points at: pretreatment, bath, jig, current distribution, post-treatment or paint. |
| **Lab** | Solution preparation in g/L, %, ppm or molarity with purity and the salt correction for metal fraction, dilution with any one box left blank, titration from titre volume to g/L, and molarity, normality, percentage and ppm for the common reagents. Each carries its formula and a worked example. |
| **Log** | A shift log for bath analysis: date, bath, pH, metal concentration, addition, free cyanide or acid, notes. Exportable as CSV. |
| **Charts** | Metal concentration and pH against date for the selected bath, drawn as inline SVG from the shift log, with the control range banded behind the line. Fewer than three readings shows an empty state instead of a chart. |
| **Flashcards** | 67 cards across pretreatment, silver, tin, paint, testing, bath control, effluent and the ISO and Lean terms. Tap to flip, then "knew it" or "not sure". Known cards come back after 1, 3, 7, 16 then 30 days; unsure ones come back in the same session. The due count and the schedule are saved. |
| **Quiz** | 31 multiple choice questions with immediate feedback, an explanation for each answer, a score at the end and a review of the ones missed. Progress is kept. |
| **Plan** | The 12-week plan: each week has a goal, three tasks and a number to present. Ticks are saved. |
| **Production** | OEE, capacity and line balancing, Cp and Cpk from pasted readings, DPMO to sigma level, cost of quality, a defect log, an NCR log, and a Pareto built from the defect log. The logs export as CSV. |

## Getting around

Six tabs sit at the bottom: Calculators, References, Defects, Lab, Log and More. The More sheet opens the remaining five: Quiz, Flashcards, Charts, Plan and Production, whose tab labels are shortened to Cards and Prod. Nothing is hidden behind a menu of menus, and every tab keeps its place when you come back.

## Offline, on your device

- No network requests of any kind: no CDN, no web fonts, no analytics, no images fetched. The file works in airplane mode.
- All data stays in the browser's local storage on the device that opens it. Nothing is sent anywhere.
- A backup button exports every log, the plan ticks, the quiz result and the flashcard schedule as one JSON file; the import restores it after showing what it will replace.
- Clearing the browser's site data deletes everything, so keep a backup.

## Opening it

1. Save `index.html` to the phone or computer.
2. Open it in Chrome or any modern browser.
3. On Android, use the browser menu and choose **Add to Home screen** so it opens like an app.

## Language and theme

Every title and label carries its English line under the Arabic, and a control in the header switches the whole interface to English (left to right) or back; the choice is remembered. A second control switches light and dark themes, and the first launch follows the device setting.

## Content

The technical content follows the author's own reference book on ISO 9001, Lean Six Sigma and metal finishing: bath parameters, thickness ranges, standards and worked examples are taken from it, and the app repeats the book's own worked examples so the numbers can be checked by hand. The solution preparation formula and the salt fraction correction are the book's; the titration and molarity conversions are standard chemistry and the app says so where they appear.

## Technical notes

- One file: inline CSS and inline JavaScript, no external assets of any kind.
- No framework, no build tools, plain HTML, CSS and JavaScript.
- Numbers use tabular lining figures so columns line up.

## Author

Ahmed Mohammed Magdy

## Licence

MIT. See [LICENSE](LICENSE).
