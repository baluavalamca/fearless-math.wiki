# Parents and Teachers

## Profiles and PINs

- Each child has their own profile (name, role, class). Progress, badges and revision are per profile.
- A parent can set a **6-digit PIN** on a profile; the child picks their tile and enters it at login.
- The **Parent Dashboard** is PIN-gated.

## Parent Dashboard tabs

| Tab | Use it to |
|---|---|
| **Overview** | A summary of the child's learning |
| **Progress** | Mastered concepts, trends over time and **mistake patterns** (which kinds of mistakes keep happening) |
| **Create** | **Create a Lesson** — type or speak a topic and let AI author a full concept that follows the Concept Contract, to extend the syllabus. Your lessons can be listed and deleted |
| **AI & Media** | Switch on the optional online features and enter keys (below) |
| **Settings** | Turn concepts and languages on or off, manage kid logins, clear media caches |

You can also attach **videos** to a concept — a local MP3/MP4 (copied into the app, so it keeps playing if the original
file moves) or a YouTube link — and get a ready-made prompt for generating an explainer video.

## Optional AI (all off by default)

| Feature | Provider choices |
|---|---|
| Tutor hints, "why was this wrong", coaching, rephrasing, Ask Robo, Homework Helper, Create a Lesson | Claude, OpenAI, Gemini, Groq, Mistral, DeepSeek, xAI, OpenRouter, Sarvam AI, Perplexity, Together, Fireworks, Qwen, Moonshot — or **Ollama / LM Studio** locally and offline. The model can be changed per provider |
| Illustrated concept posters | OpenAI Images (cached on disk per concept, so each picture is generated once) |
| Natural Indian voices, speech-to-text | Sarvam AI (Bulbul TTS / speech-to-text); falls back to the computer's own voice |

### Guardrails

- The AI only sees the **verified concept** and the current question — never the child's name, profile or history.
- Answers are always checked by the local maths layer; the AI never decides right or wrong.
- Responses must be structured JSON; anything else is discarded and the app quietly uses the authored content. A child
  never sees an AI error.
- Responses are cached on disk (cheaper, and repeats work offline).
- API keys are encrypted with Windows' secure storage (Electron `safeStorage`) when available.
