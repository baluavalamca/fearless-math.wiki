# Teaching Method

The full standard lives in `docs/METHODOLOGY.md`. This page is the short version.

## The Fear-Free Charter (enforced by code)

| Rule | How the app enforces it |
|---|---|
| Never formula-first | Lesson tabs always run Story → Picture → Meaning → Steps → Another way → Examples |
| See it before you read it | Every concept has a "👀 See it" gallery: at least one group of **5+ picture examples** before symbols |
| Teach first, then practise | Practice stays locked until the lesson has been opened; the concept stays one tap away |
| 3 hints before any answer | The content validator rejects questions without three hints |
| No red ✗ | A wrong answer gets "let's look again" plus the authored fix for *that exact mistake* |
| Offline mistake diagnosis | Multiple-choice distractors carry a `mistakeTag` mapped to the concept's `commonMistakes` |
| Mastery = understanding | Pass threshold (typically 80%) **and** a teach-back ("explain it in your own words") |
| Prerequisite gating | A concept unlocks only when its prerequisites are mastered |
| Spaced revision | Adaptive SM-2-style reviews: first check after the concept's authored interval, then longer gaps for concepts a child keeps getting right, sooner for ones they fumble |
| Effort, not speed | Badges reward trying again and explaining, never time |
| Grounded truth | Answers are judged by the local maths layer, **never by AI**; AI only gives Socratic hints |
| Local & Indian | Stories use Indian names, festivals, bazaars, food and villages |

## The Concept Contract

Every concept is one JSON file that must contain:

- **Identity & graph** — `id`, `name`, `grade`, `strand`, `prerequisites`
- **Meaning** — `whatIsIt`, `whyNeeded`, `realLifeUses`, `vocabulary`
- **Story** — an Indian story → the problem hidden in it → the answer in the story
- **Pictures** — a hero `visual` and the `teachingGallery`
- **Methods** — the `standardMethod` plus at least one easy method (mental, abacus, Vedic or alternate) and a
  `trickPractice` drill for the shortcut itself
- **Examples** — 2+ worked examples with steps and pictures
- **Mistakes** — 2+ `commonMistakes`, each with a fix
- **Practice** — easy / medium / challenge
- **Mastery** — `masteryCheck` (questions, pass threshold, teach-back), `teachBackPrompt`, `revisionCard`

It maps to the NEP 2020 / NCERT **5E** model (Engage → Explore → Explain → Elaborate → Evaluate).
`schema/concept.schema.json` defines the contract and `tools/validate-content.js` enforces it — see
[[Content Packs and Authoring]].
