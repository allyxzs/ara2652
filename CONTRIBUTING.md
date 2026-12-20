# Contributing to ARA 2652 — Earth Cartographer · Plains

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions of landscape-reading knowledge — drainage, soils, land units, old channels, trail and farm mapping on plains — are especially welcome.

## Ground rules
- **Local-first:** the agent must keep working offline from `index.html`, with no accounts, trackers, analytics or network calls. Map notes stay in browser storage.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. A change that adds or edits text in one language must update the other two in the same pull request, keeping meaning equivalent. Landscape terms need care: "swale", "baixada" and "hondonada" overlap but are not identical everywhere — explain, do not just translate.
- **Accuracy honesty:** sketches are not surveys. Never imply legal boundary weight; point cadastral questions to licensed surveyors and official data.
- **No build step:** plain HTML, CSS and JavaScript only.

## Running the tests
```bash
node tests/run.mjs
```
The suite checks that the page, the three READMEs, the banner and the workflows exist and stay consistent. It must pass before and after your change; CI runs the same command on every push and pull request.

## Making a change
1. Fork and branch from `main`, e.g. `fix/swale-legend-wording`.
2. Keep each commit focused, imperative messages: "Add old-channel reading steps".
3. Update `docs/guide.md` and `examples/scenarios.md` when advice changes.
4. Add a line to `CHANGELOG.md` under Unreleased.
5. Open a pull request in any of the three languages, describing what changed, why, and how you tested it.

## Style
- Drainage first, then soils, then human lines — keep that order in explanations.
- Concrete signs over abstractions: "pale sand levee", "gallery forest arc".
- Metric units; state scale and orientation whenever a sketch is described.

## Reporting problems
Open an issue with language, browser, the area description you entered, the agent's reading, and what the ground actually showed. Region and season matter — include both.
