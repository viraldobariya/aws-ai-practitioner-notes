# Why AWS Managed AI Services Exist — and How They Fit Next to Bedrock & SageMaker

## The core idea

AWS's managed AI services are **pre-trained ML models exposed as plain API calls** — you send data (text, an image, audio), you get back a structured result (sentiment, a bounding box, a transcript), and you never touch a training job, a GPU, or a hyperparameter. This is a genuinely different point on the AI spectrum from the rest of this notes project: Bedrock gives you access to general-purpose foundation models you can prompt or fine-tune yourself; SageMaker gives you the full toolchain to build, train, and deploy a model from scratch; the managed AI services covered in this module give you a model AWS already built, trained, and tuned for one specific job — translation, OCR, speech-to-text, recommendations — that you simply call.

The AWS course groups about a dozen of these services into a rough taxonomy by *what kind of input they understand*:

```
Text & Documents   →  Comprehend, Translate, Textract
Vision             →  Rekognition
Search             →  Kendra
Chatbots           →  Lex
Speech             →  Polly, Transcribe
Recommendations    →  Personalize
```

Amazon Q, Bedrock, SageMaker, and SageMaker JumpStart sit alongside this taxonomy as the more general-purpose, more flexible options — covered in their own modules (5, 3, and 8).

## Why these exist at all, and what you're actually paying for

A few properties are common to every service in this module, and they're the real reason to reach for one instead of building the equivalent yourself on SageMaker:

- **Responsiveness and availability** — these are production services AWS operates, not a model you deployed and now have to keep healthy yourself.
- **Redundancy and regional coverage** — deployed across multiple Availability Zones and regions by default, with no extra configuration on your part.
- **Performance tuned per use case** — AWS runs each service on the specialized CPU/GPU hardware that specific workload actually needs, and prices it accordingly, rather than you guessing at an instance type.
- **Token-based / usage-based pricing** — you pay for what you actually process (characters translated, minutes transcribed, images analyzed), with no idle infrastructure cost.
- **Provisioned throughput options** — for workloads with predictable volume, several of these services (Transcribe, Translate, Lex, among others) offer a provisioned/dedicated-capacity pricing option for more consistent performance and often a lower effective rate at scale — conceptually the same trade-off as Bedrock's Provisioned Throughput, covered in `02_bedrock_throughput_pricing_and_inference_profiles.md`.

## When to reach for which layer

This is the practical decision most real projects actually need to make, and it's worth having as a mental checklist before reaching for any of them:

| Your situation | Reach for |
|---|---|
| A common, well-defined task that AWS already solved (translate text, transcribe a call, extract text from a form, moderate an image) | A managed AI service from this module |
| You need a general-purpose model you can prompt, customize, or build RAG/Agents on top of | Amazon Bedrock |
| You need to train a genuinely custom model from your own data/architecture, or need full control over the ML lifecycle | Amazon SageMaker |
| You want a quick-start pretrained model you can still fine-tune or deploy yourself, without Bedrock's managed-API wrapper | SageMaker JumpStart |

In practice, real systems usually combine more than one layer: a support-ticket pipeline might use **Transcribe** to turn a call recording into text, **Comprehend** to pull out sentiment and key phrases, and a **Bedrock** model to draft the actual reply — three different layers of the AI stack, each doing the piece it's actually best at, rather than one model trying to do everything.

## A note on how fast this corner of AWS moves

Managed AI services are also where AWS discontinues or sunsets things faster than almost anywhere else in the catalog — this module flags at least one service (Amazon Mechanical Turk, in `05_recommendations_and_human_in_the_loop.md`) that the course still teaches as current but has actually been shut down as of this writing. Treat every "use cases" list in this module as broadly correct and exam-relevant, but double-check a service's actual current availability in the console before building anything real on top of it.

---

## Module Index

1. `00_why_managed_ai_services_and_taxonomy.md` — this file
2. `01_text_and_language_services.md` — Comprehend (incl. custom classification, NER, custom entity recognition), Translate
3. `02_speech_services.md` — Transcribe (incl. custom vocabularies/language models, toxicity detection), Polly
4. `03_vision_and_content_moderation.md` — Rekognition (incl. custom labels, content moderation, Augmented AI integration)
5. `04_search_and_conversational_ai.md` — Kendra, Lex
6. `05_recommendations_and_human_in_the_loop.md` — Personalize (incl. recipes), Mechanical Turk (now shut down), Amazon Augmented AI (A2I)
7. `06_healthcare_ai_services.md` — Comprehend Medical, Transcribe Medical, AWS HealthScribe
8. `07_ai_ml_hardware_and_infrastructure.md` — GPU EC2 instances, AWS Trainium, AWS Inferentia
9. `08_pricing_and_cheatsheet.md` — consolidated exam cheat sheet
