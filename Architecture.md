# Architecture

```mermaid
flowchart LR
  subgraph Renderer["Renderer (React + Vite)"]
    UI["screens/*<br/>components/* visuals"]
    F["exampleFactory / practiceFactory<br/>speech / voice"]
  end
  P["preload.js<br/>the only bridge<br/>(contextIsolation on)"]
  subgraph Main["Electron main process"]
    M["main.js<br/>window + IPC"]
    L["logic.js<br/>maths truth layer"]
    D["db.js<br/>SQLite or JSON"]
    C["contentLoader.js<br/>content packs"]
    A["aiService.js<br/>grounded AI (optional)"]
    MS["mediaService.js / videoService.js"]
  end
  UI --> P --> M
  M --> L & D & C & A & MS
```

## Main process (`electron/`)

| File | Responsibility |
|---|---|
| `main.js` | App entry, window, registers every IPC handler |
| `preload.js` | Exposes a small, explicit API to the page (profiles, concepts, practice, mastery, badges, dashboard, AI, media, videos). The renderer has no Node access |
| `logic.js` | Pure functions: answer checking (fractions and number normalisation), mastery decision, prerequisite unlocking, SM-2 spaced revision |
| `mistakeFamilies.js` | Groups concepts that draw on the same underlying skill, so a child's wrong answers show up as cross-concept mistake patterns |
| `db.js` | Storage with one API over **better-sqlite3** or a **JSON file** fallback. Tables: profiles, concept progress, attempts, badges, disabled concepts, enabled languages |
| `contentLoader.js` | Loads the versioned content packs, language selection and per-concept English fallback |
| `aiService.js` | Optional grounded AI with guardrails (verified concept as context, JSON-only answers, disk cache, encrypted keys, no personal data) and a registry of 16 providers including local Ollama / LM Studio |
| `mediaService.js` | Optional illustrated posters (OpenAI Images, cached) and Sarvam AI voices |
| `videoService.js` | Videos per concept: a local MP3/MP4 (copied into the app's own storage so it keeps working if the original moves) or YouTube links |

## Renderer (`src/`)

- `App.tsx` routes between Onboarding, Ganita Grove, Lesson Player, Practice and the other screens.
- `api.ts` is a typed mirror of the preload bridge.
- `components/` holds ~45 visual components, rendered from the concept's `visual` description by `VisualRenderer.tsx`
  (2D with SVG, 3D with three.js, formulas with KaTeX).
- `exampleFactory.ts` and `practiceFactory.ts` generate unlimited examples and questions with computed answers.
- `speech.ts` / `voice.ts` read text aloud offline and speak maths the way children say it.

## Design principles

- **Offline first** — everything a child needs works without internet; online features degrade silently.
- **Truth lives in code** — correctness comes from `logic.js` and the generators, never from a model.
- **Least privilege** — the page talks to the system only through `preload.js`.
- **Data stays local** — progress is stored on the PC; AI calls never include personal data.
