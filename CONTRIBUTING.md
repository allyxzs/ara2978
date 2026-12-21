# Contributing to ARA 2978 — Everyday Guide · Breakfast

Thank you for helping improve this local-first, trilingual (EN/PT/ES) breakfast Everyday Guide agent. Small, focused changes are welcome: better ingredient combinations, honest timings, sensible portion ranges, and clear signposting to professional advice where needed.

## Ground rules
- Local-first always: no accounts, no tracking, no network calls for preferences or questions. Anything typed stays on the device unless the user explicitly exports it.
- i18n parity: every user-facing string must exist in English, Portuguese (pt-BR), and Spanish (es) with the same meaning. Update all three in the same pull request, and keep `README.md`, `README.pt-BR.md`, and `README.es.md` in step.
- Responsible guidance: portions are ranges, never prescriptions. Allergy, medical-diet, and infant-feeding questions must point to qualified professionals.
- Accessibility and dependency-free: contrast, visible focus, keyboard-friendly controls, plain HTML/CSS/JavaScript in `index.html`, offline by opening the file.

## Before you open a pull request
- Run the tests: `node tests/run.mjs` (Node 20, same as CI). All checks must pass.
- Open `index.html` locally and try ingredient, time, and need filters in all three languages.
- Describe what changed, why, and how you tested it. One topic per pull request.

## Ideas that fit this role
Use-it-up suggestions for stale bread and wilting greens, seasonal pairing explanations, child-friendly tasting plates, pre- and post-training breakfasts, and shopping "unlock" ingredients. Product promotion and server-dependent ideas do not fit.

## Reporting problems
Open an issue with browser, language, steps to reproduce, and expected versus actual behaviour.
