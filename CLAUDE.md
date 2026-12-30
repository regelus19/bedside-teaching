# Bedside Teaching Series — rules for AI assistants

Owner: J.J. Cruz, BSN, RN (GitHub: regelus19). Live site: https://regelus19.github.io/bedside-teaching/
Audience: ICU / CVICU bedside nurses and orientees. Owner is not a developer — explain changes in plain English.

## What this repo is
- A set of interactive clinical teaching modules for critical care nursing, plus a hub page (`index.html`).
- Each module lives in its own folder as ONE self-contained `index.html` (inline CSS + JS, no build step, no frameworks that need installing). Google Fonts link is the only allowed external load.
- Publishing: every push to `main` auto-deploys to GitHub Pages (`.github/workflows/pages.yml`). Pushing to `main` = going live.

## Adding or updating a module
1. Folder name: short, lowercase, hyphenated (e.g. `breath-room/`).
2. Add a card to the hub `index.html` in the right category (Hemodynamics & Devices / Cardiac Surgery & Decision Support / Other Bedside Tools). New modules get the badge `LIVE · NEW`.
3. Add a line to `README.md` listing the folder and title.
4. Never delete or rename an existing module folder — the links are shared with staff.

## Module format (match existing modules)
- Tabbed modules; include where relevant: clinical gems, unit-specific views (CVICU / MICU / Neuro ICU), quiz with rationales, printable quick card, sources tab.
- Writing style: STE80 — short sentences, active voice, consistent terms, clear instructions. Pathophysiology as compressed arrow chains ("A → B → C").
- Use diagrams, interactive calculators/simulators, or animations only when they make the content clearer.
- Design: light theme across all reading surfaces, navigation, quizzes, answer states and explanations; teal / oxblood / gold clinical palette; Fraunces (headings), IBM Plex Sans (body), Space Mono (labels/data). Preserve intentionally dark monitor/plotting surfaces and clinical color cues. Prioritize 4.5:1 text contrast, including dynamically rendered content, regardless of device dark-mode preference. Keep the mobile-friendly layout and each module self-contained.
- Quiz answers must be spread across A–D, not clustered in one letter.

## Clinical accuracy rules
- Do not invent doses, thresholds, targets, device settings or diagnostic criteria. Use published guidelines/trials or sources the owner provides.
- Tag numbers: GUIDELINE (published source), TYPICAL (common practice range), VERIFY LOCAL (depends on unit protocol).
- Dosing and targets must reflect real practice in the right setting (CVICU vs MICU vs Neuro ICU), not just textbook ranges. Bojar's Manual of Perioperative Care in Adult Cardiac Surgery is the CVICU reference.
- Simulators and calculators must be labeled as educational models, not validated clinical tools.
- Every module carries an "educational supplement only — follow institutional policy and provider orders" notice.

## Privacy (public repo)
- No patient information of any kind: no real names, initials, ages, dates, MRNs, room numbers.
- Teaching cases must be de-identified composites. No staff names, internal URLs, or hospital server paths.
- Modules must not send or store patient data (local browser storage only for preferences such as theme or tab).
