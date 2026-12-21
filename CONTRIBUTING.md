# Contributing to ARA 3050 — Dreamer

Thanks for helping the Dreamer of the Shooting Stars set shine a little steadier. This is a small, local-first, trilingual (EN/PT/ES) static project: one `index.html`, documentation in `docs/`, examples in `examples/`, and checks in `tests/run.mjs`. There is no build step and no server to run.

## Ground rules
- **Local-first:** user dream notes, wishes, and entries must stay in the browser. Do not add analytics, trackers, remote fonts that leak usage, or network calls for user content. Any export must be an explicit user action.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR), and Spanish. If you add or change a label, prompt, README section, or guide paragraph in one language, update the other two in the same change and keep the structure parallel.
- **Creative, not clinical:** the Dreamer is a dreams & fantasy companion. Do not add medical, therapeutic, or fortune-telling claims. Interpretations are imaginative prompts.
- **Privacy:** never commit real dream journals, personal data, tokens, or screenshots containing private entries. Use invented examples like those in `examples/scenarios.md`.

## Making a change
1. Open `index.html` directly in a browser, or serve the folder with any static file server.
2. Make the smallest change that solves the problem. Keep the Shooting Stars / Dreamer voice: luminous, brief, and kind.
3. If you touched strings, verify EN/PT/ES parity by switching languages and checking every screen.
4. Run the test suite before proposing the change:

```sh
node tests/run.mjs
```

The suite checks that the required static files exist and that the page keeps its trilingual, local-first markers. A failing check usually means a missing file, a renamed path, or a lost language string — fix the cause rather than weakening the test.

## Documentation changes
- User-facing behavior belongs in `docs/guide.md` in all three languages.
- New usage patterns belong in `examples/scenarios.md`: a full English scenario plus Portuguese and Spanish summaries.
- Release notes go in `CHANGELOG.md`.

## Proposing
Describe what changed, why, which languages you updated, and paste the output of `node tests/run.mjs`. Small, focused proposals with parity intact are the easiest to accept. Obrigado! ¡Gracias! Thank you!
