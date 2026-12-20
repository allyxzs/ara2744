# Contributing to ARA 2744 — Habitat Guardian · Butterflies

Thank you for improving this local-first, trilingual habitat-guardian agent for butterflies.

## Ground rules
- **Local-first:** no accounts, trackers, remote fonts or network calls for core features. Habitat logs stay in the browser until exported.
- **i18n parity:** every user-facing string must exist in English, Português (pt-BR) and Español. Update all three READMEs together when behaviour changes.
- **Habitat integrity:** preserve effort, zeros, management history, plant identification uncertainty and before/after evidence in every export.
- **Wildlife ethics:** no handling or moving larvae without expert advice and permission; do not publish precise rare-species locations; use native plants and avoid pesticides.
- **Accessibility:** visible keyboard focus, explicit labels and sufficient contrast in all languages.

## Development
Open `index.html` directly — no build step. Keep the page self-contained and dependency-free.

## Tests
Run before every pull request:

```sh
node tests/run.mjs
```

Update `tests/run.mjs` when structure, language keys or required files change. CI runs the same command.

## Pull requests
State the habitat workflow changed, languages verified, test output, and effect on exported management records. Prefer small focused commits.

## Português
Mantenha local-first, paridade EN/PT/ES, integridade do habitat e execute `node tests/run.mjs` antes de enviar.

## Español
Mantenga local-first, paridad EN/PT/ES, integridad del hábitat y ejecute `node tests/run.mjs` antes de enviar.
