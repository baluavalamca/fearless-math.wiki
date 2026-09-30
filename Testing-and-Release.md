# Testing and Release

## Tests (no framework needed)

```bash
npm test
```

Runs four plain-Node suites:

| Suite | Covers |
|---|---|
| `tests/logic.test.js` | The pure learning logic (answer checking, mastery, unlocking, spaced revision) and content loading |
| `tests/store.test.js` | Storage queries behind the Mistake Clinic and the Parent Dashboard |
| `tests/ai.test.js` | The AI service's pure functions (no network or key needed) |
| `tests/practice.test.js` | Coverage gate: every generator and level gives 25+ unique questions, each with 3+ hints, all verified by the real answer checker |

## Quality gates

```bash
npm run validate-content   # every concept: schema + pedagogy rules + answer keys
npm run validate-i18n      # Hindi / Telugu packs structurally identical to English
```

Run both in CI and before every release; a concept that fails isn't shipped.

## Building the Windows installer

```bash
npm run dist
```

- Produces `release/FearlessMath Setup <version>.exe` (NSIS). The installer lets users choose the install folder and adds
  Desktop and Start-menu shortcuts.
- `npm run pack` makes an unpacked folder for a quicker smoke test.
- Content packs are copied **outside** the app bundle (`resources/content-packs/`) so they can be updated without a new
  installer.
- The first build downloads Electron (~100 MB).
- The icon is `build/icon.ico` (Fraction Fox, original artwork).

PowerShell helpers in `tools/` (`prod-build.ps1`, `prod-nsis.ps1`, `verify-build.ps1`, `check-fonts.ps1`) help with production builds
and checking the result.
