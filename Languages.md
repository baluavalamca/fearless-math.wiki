# Languages

FearlessMath has a global language toggle: **English / हिंदी / తెలుగు**.

- Translated packs reuse the **same concept ids** as English, so progress, unlocking and answer checking are shared across
  languages.
- If a concept isn't translated yet, that concept **falls back to English** automatically.
- Only **prose** is translated. Numbers, answers, formulas, KaTeX, `mistakeTag`s, ids, prerequisites and every numeric
  visual property stay byte-identical to English — a translation can change how a lesson *reads*, never what it teaches
  or how it's graded.
- Parents can enable or disable languages in the dashboard.

## Rollout order

Translate a whole class band at a time, youngest first (matching NEP 2020's mother-tongue emphasis in the early years):
Foundation + Class 3–5 → Class 6–8 → Class 9–10 → Class 11–12 and Olympiad.

## Translation pipeline

The script owns the JSON structure and sends only prose strings to the model, then writes the translations into a copy of
the English concept — so the maths can't be damaged.

```bash
# 1. Dry run (no key needed) — how many strings a band has
node tools/translate-pack.js --src content-packs/cbse-pp1-2-en-v1/concepts --lang hi --dry

# 2. Translate (any OpenAI-compatible provider; key in FM_TRANSLATE_KEY)
node tools/translate-pack.js --src content-packs/cbse-pp1-2-en-v1/concepts --lang hi --out content-packs/cbse-pp1-2-hi-v1/concepts

# 3. Prove structural parity with English
npm run validate-i18n
```

4. A human reviews the **wording only** — structure and answers are already guaranteed.
5. Build and ship.

A maths glossary (`tools/i18n-glossary/`) keeps terms consistent. Hindi and Telugu fonts (Noto Sans Devanagari / Telugu)
are bundled so text renders correctly offline.
