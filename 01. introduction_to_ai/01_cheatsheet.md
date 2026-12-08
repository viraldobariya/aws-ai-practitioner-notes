# Introduction to AI — Quick Recap

A short module, so a short cheat sheet — the real depth for ML mechanics and GenAI internals lives in modules 3 and 6.

## One-line definitions

- **AI** — the whole field: any technique that mimics a human-like capability (perception, reasoning, language, decision-making).
- **Machine Learning** — the subset of AI that learns patterns from data instead of following hand-coded rules.
- **Deep Learning** — the subset of ML using layered neural networks, especially strong on unstructured data (images, audio, raw text).
- **Generative AI** — the subset of deep learning that *creates* new content, rather than just classifying or predicting.

Nesting, smallest to largest: **Generative AI ⊂ Deep Learning ⊂ Machine Learning ⊂ Artificial Intelligence.**

## The core AI/ML loop

```
Training Dataset  →  [Classification Algorithm]  →  Trained Model  →  predicts on new, unseen input
```

Every model in this entire notes project — from a basic classifier to a foundation model — is a variation on this same loop, differing mainly in data scale, compute scale, and algorithm sophistication.

## History dates worth remembering

| Era | Milestone |
|---|---|
| 1950s | Turing Test proposed; the term "Artificial Intelligence" coined |
| 1970s | Expert systems (rule-based) — e.g. MYCIN |
| 1990s | Machine Learning & data mining take over from hand-coded rules |
| 1997 | IBM Deep Blue beats world chess champion Garry Kasparov |
| 2016 (2010s wave) | Google's AlphaGo beats Go champion Lee Sedol — deep learning milestone |
| 2020s | Generative AI goes mainstream; AI ethics/regulation become a mainstream conversation |

## Exam-relevant use cases to recall

Transcription/translation, game-playing (chess/Go/StarCraft), autonomous vehicles, speech recognition/generation, code suggestion, medical diagnosis, business process automation, fraud detection, and Intelligent Document Processing (CV + Deep Learning + NLP combined — the mechanism behind Amazon Textract).

## Related files in this module

1. `00_what_is_ai_and_how_it_works.md` — AI as a field, the training loop, AI history, AI/ML/DL/GenAI nesting, use cases, IDP example
2. `01_cheatsheet.md` — this file

Deeper ML mechanics (types of learning, model training details, metrics): `06. ai_and_machine_learning/`.
GenAI/LLM internals (tokenization, embeddings, diffusion models): `03. amazon_bedrock_and_genai/00_genai_concepts_and_fundamentals.md`.
