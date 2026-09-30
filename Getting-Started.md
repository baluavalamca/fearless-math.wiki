# Getting Started

## Requirements

- Windows 10/11
- **Node.js 18+** (for development)
- Internet only for the first `npm install` / first installer build (Electron downloads ~100 MB) and for optional AI features

## Run in development

```bash
git clone https://github.com/baluavalamca/fearless-math.git
cd fearless-math
npm install          # first time only
npm run dev          # Vite dev server + Electron window with hot reload
```

`run-dev.bat` does the same with a double-click.

> **SQLite is optional.** If `better-sqlite3` can't compile on your machine, the app automatically uses a JSON file store
> with the same API. Install the Visual Studio Build Tools later to switch to SQLite — no code change needed.

## Useful commands

| Command | What it does |
|---|---|
| `npm run dev` | Develop with hot reload |
| `npm test` | Pure-logic tests: answer checking, mastery, unlocking, revision, storage, AI guardrails, practice generators |
| `npm run validate-content` | Quality gate for every concept (schema + pedagogy rules + answer keys) |
| `npm run validate-i18n` | Checks Hindi / Telugu packs are structurally identical to English |
| `npm run build` | Production renderer build (`dist/`) |
| `npm start` | Run Electron against the built renderer |
| `npm run pack` | Unpacked app folder for a quick smoke test |
| `npm run dist` | Windows installer → `release/FearlessMath Setup <version>.exe` |

## First launch

1. **Onboarding** — create a learner: name, role, and class (PP1 → Class 12). A parent can add a 6-digit PIN per profile.
2. **Ganita Grove** (home) — greeting, "continue where you left off", search, and a card per class stage.
3. Open a class → pick a strand world (e.g. *Fraction Kitchen*) → a concept. Concepts whose prerequisites aren't mastered
   yet stay locked.
4. Go through the lesson; **practice unlocks after the lesson**; finish with the mastery check and a teach-back.

See [[Features Tour]] for everything else.
