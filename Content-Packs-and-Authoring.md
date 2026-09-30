# Content Packs and Authoring

## Packs

Concepts ship in **versioned content packs** under `content-packs/`, loaded at startup by `electron/contentLoader.js`:

| Pack | Concepts |
|---|---|
| `cbse-pp1-2-en-v1` | 27 — Foundation (PP1 – Class 2) |
| `cbse-class3-5-en-v1` | 206 — Class 3 → Class 12, Aptitude, Reasoning |
| `…-hi-v1`, `…-te-v1` | Hindi and Telugu versions of both packs (same concept ids) |

In the installed app, packs live **outside** the app bundle (`resources/content-packs/`), so new or corrected content can
be delivered by replacing that folder — no reinstall.

Parents can switch individual concepts off (Settings), and AI-authored lessons from **Create a Lesson** are stored
alongside as user concepts.

## Adding a concept

1. Copy an existing concept, e.g. `content-packs/cbse-class3-5-en-v1/concepts/frac-01-equal-parts.json`.
2. Fill **every** section of the Concept Contract ([[Teaching Method]]): story, See-it gallery, methods, trick drill,
   worked examples, common mistakes with fixes, practice, mastery check, teach-back, revision card.
3. Use `prerequisites` to place it in the learning graph (it stays locked until those are mastered).
4. Run the quality gate:

   ```bash
   npm run validate-content
   ```

   It checks the JSON schema, the pedagogy rules (3 hints per question, ≥5 gallery pictures, ≥2 worked examples and
   mistakes, an easy method, a trick drill) and every answer key.
5. Teacher review, then set `meta.reviewStatus: "approved"`.
6. Restart the app — the concept appears in Ganita Grove.

## Practice generators

Each practice level is backed by a generator (`src/practiceFactory.ts`) that produces **25+ unique, self-verifying
questions**, and the Example Factory (`src/exampleFactory.ts`) creates unlimited worked examples. Because answers are
computed by code, they are correct by construction.

## Reference docs in the repo

`docs/METHODOLOGY.md` (the standard), `docs/VEDIC-MATH-REFERENCE.md` (tricks), `docs/CURRICULUM-COVERAGE-AUDIT.md`,
`docs/SYLLABUS-COVERAGE.html`, `docs/MULTI-SUBJECT-PLAN.md`, `docs/IMPROVEMENT-ROADMAP-2026-08.md`.
