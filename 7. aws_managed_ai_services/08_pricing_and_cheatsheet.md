# AWS Managed AI Services — Exam Cheat Sheet

One-page recap of this module. Read the other files for the full explanations — this is the cram sheet.

## Service → one-line purpose

| Service | One-line purpose |
|---|---|
| **Comprehend** | NLP on text — language, entities, key phrases, sentiment, syntax, topic modeling; Custom Classification and Custom Entity Recognition for your own categories/terms |
| **Translate** | Neural machine translation between languages, real-time or batch |
| **Textract** | OCR + structure — extracts text, forms (key-value), and tables from scanned documents |
| **Transcribe** | Speech → text (ASR); PII redaction, language ID, custom vocabularies/language models, voice-based toxicity detection |
| **Polly** | Text → speech; lexicons (pronunciation), SSML (delivery control), multiple voice engines, speech marks (lip-sync/highlighting) |
| **Rekognition** | Image/video analysis — labeling, facial analysis/search, celebrity recognition, pathing, content moderation, Custom Labels |
| **Kendra** | ML-powered natural-language document search across many data sources |
| **Lex** | Build chatbots (voice + text) via intents and slots, fulfilled through Lambda |
| **Personalize** | Real-time personalized recommendations, via pre-built "recipes" |
| **Mechanical Turk** | Crowdsourced human task marketplace — **permanently shut down September 30, 2026** |
| **Amazon A2I** | Routes low-confidence ML predictions to human reviewers; high-confidence ones pass straight through |
| **Comprehend Medical** | NLP on clinical text — medical entities, DetectPHI |
| **Transcribe Medical** | HIPAA-compliant medical speech → text |
| **AWS HealthScribe** | Generates clinical notes directly from a patient-clinician conversation |

## The taxonomy (how the course groups them)

```
Text & Documents  → Comprehend, Translate, Textract
Vision            → Rekognition
Search            → Kendra
Chatbots          → Lex
Speech            → Polly, Transcribe
Recommendations   → Personalize
```

## Exam gotchas / things that are easy to mix up

- **Comprehend vs. Comprehend Medical** — same underlying idea (NLP → structured insight from text), but Medical is tuned for clinical vocabulary and adds `DetectPHI`. Plain Comprehend has no medical-entity awareness.
- **Transcribe vs. Transcribe Medical** — Medical is HIPAA-compliant and trained on medical terminology; don't use plain Transcribe for anything handling PHI.
- **NER vs. Custom Entity Recognition (Comprehend)** — NER is general-purpose (people, places, dates); Custom Entity Recognition is trained on *your* business-specific terms (policy numbers, escalation phrases).
- **Kendra vs. a Bedrock Knowledge Base** — both solve "find relevant info," but Kendra is a standalone search product; a Knowledge Base can actually be built *on top of* an existing Kendra index (Kendra-backed KB).
- **Lex vs. Bedrock-backed chatbot vs. Amazon Q Business** — Lex is deterministic, intent/slot-driven. A Bedrock FM chatbot is flexible/open-ended, optionally RAG-grounded. Amazon Q Business is AWS's managed enterprise-Q&A product, closer to the Bedrock end of this spectrum.
- **Rekognition content moderation ≠ Bedrock Guardrails** — Rekognition moderates images/video specifically; Guardrails moderate LLM prompts/responses (text, and some image content filtering) — related concept, different product, different modality focus.
- **Mechanical Turk is dead** — shut down permanently September 30, 2026, including as a workforce option inside SageMaker Ground Truth and Amazon Augmented AI. The exam may still reference it as a concept; production systems cannot use it anymore.
- **Trainium = training chip, Inferentia = inference chip** — don't swap these. Trainium3 is AWS's current newest generation (3nm); Inferentia2 is the latest confirmed Inferentia generation as of this writing.
- **Personalize recipes are only about recommendations** — `USER_PERSONALIZATION`, `PERSONALIZED_RANKING`, `POPULAR_ITEMS`, `RELATED_ITEMS`, `PERSONALIZED_ACTIONS`, `USER_SEGMENTATION`. None of these overlap with Comprehend's classification/entity world.
- **A2I's workforce options** — your own employees, a vetted vendor workforce, or (historically) Mechanical Turk. With Mechanical Turk gone, it's now your own workforce or a vendor workforce only.

## Decision framework recap

| Need | Reach for |
|---|---|
| A specific, well-known task AWS already solved | A managed AI service from this module |
| General-purpose model you can prompt/customize/RAG | Amazon Bedrock |
| Full custom model training/control | Amazon SageMaker |
| Pretrained model you still want to fine-tune/deploy yourself | SageMaker JumpStart |

## Related files in this module

1. `00_why_managed_ai_services_and_taxonomy.md`
2. `01_text_and_language_services.md`
3. `02_speech_services.md`
4. `03_vision_and_content_moderation.md`
5. `04_search_and_conversational_ai.md`
6. `05_recommendations_and_human_in_the_loop.md`
7. `06_healthcare_ai_services.md`
8. `07_ai_ml_hardware_and_infrastructure.md`
9. `08_pricing_and_cheatsheet.md` — this file
