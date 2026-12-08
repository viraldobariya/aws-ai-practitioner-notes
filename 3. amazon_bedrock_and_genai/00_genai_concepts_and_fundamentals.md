# GenAI Concepts & Fundamentals

## What is Generative AI?

Generative AI (Gen-AI) is a subset of Deep Learning. It generates **new** data that resembles the data it was trained on — text, images, audio, code, video. The underlying pattern is always the same: a model is pretrained on a huge pile of unlabeled data, and that pretraining gets adapted toward a broad range of downstream tasks — text generation, summarization, information extraction, image generation, chatbots, question answering.

### Foundation Models

To generate data at all, you need a **Foundation Model (FM)** — a model trained on a very wide variety of input data, often costing tens of millions of dollars to train. GPT-4o, for example, is the foundation model behind ChatGPT. Major FM providers include OpenAI, Meta, Amazon, Google, and Anthropic. Some FMs are open-source and free (Meta's Llama, Google's BERT); others are commercially licensed (OpenAI, Anthropic).

### Large Language Models (LLMs)

An LLM is a type of AI designed to generate coherent, human-like text. They're usually very large — billions of parameters, trained on books, articles, websites, and other text. They handle translation, summarization, Q&A, and content creation.

### State-of-the-art (SOTA) vs. frontier models

Two labels that sound interchangeable but mean different things, and both show up constantly in model announcements and vendor comparisons.

**SOTA** is the older, more general research term: the best known performance on a **specific task or benchmark** at a given time. It's always relative to something measurable — a translation benchmark, an image-classification dataset, a protein-folding challenge — and the title changes hands often as new papers publish better scores. A small, narrow model can absolutely be SOTA in its own niche; SOTA says nothing about how broadly capable a model is outside that one benchmark.

**Frontier model** is a newer term (it took off around 2023) for the most capable **general-purpose** systems at the overall leading edge — enormous models, trained with huge compute and data budgets, built by a handful of well-funded labs, and capable across reasoning, coding, writing, and analysis all at once. The term shows up most in AI policy and safety discussions, since genuinely new and potentially risky capabilities tend to appear in these models first — some regulatory definitions even draw the line using a training-compute threshold.

The practical difference: SOTA = best at a measured task. Frontier = outer edge of general capability. A frontier model is usually SOTA on many benchmarks at once, but a model that's SOTA on one specific benchmark isn't necessarily a frontier model — and both labels keep moving as new models ship.

### How generation actually works: next-token prediction

You give the model a prompt, and it generates a response by repeatedly predicting the single most likely *next token*, one at a time:

```
"After the rain, the streets were ___"
  wet       0.40
  flooded   0.25
  slippery  0.15
  empty     0.10
  muddy     0.05
  clean     0.03
  blocked   0.02
```

An algorithm then *samples* one word from that probability list — which is exactly why the same prompt can produce a different answer for two different users, or even the same user twice. Generation is fundamentally **non-deterministic**.

**Production insight:** this non-determinism is the whole reason `temperature`, `Top P`, and `Top K` exist (see the next file) — they control *how* that sampling happens. It's also why you can't test an LLM-backed feature by asserting on an exact output string; you validate structure instead (does the JSON match the schema? are the required fields present?), or you lean on evaluation metrics like ROUGE/BLEU/BERTScore (covered in the Model Evaluation file).

### Generative AI beyond text

The same idea extends to other modalities:
- **Text → image**: "Generate a blue sky with white clouds and the word 'Hello' written in the sky."
- **Image → image**: "Transform this image in Japanese anime style."
- **Image → text** (multimodal understanding): "Describe how many apples you see in the picture" → "The picture shows one apple. The other fruit is an orange."

## Diffusion Models

Diffusion models are how most text-to-image systems work under the hood — Stable Diffusion, DALL·E, Midjourney, and most video generators all use this idea. They create new data (images, audio, video, even molecules) by learning to **reverse a gradual noising process**.

**Forward process (training-time, easy):** take a real image, add small amounts of random noise over hundreds of steps until it becomes pure static.

**Reverse process (what the model actually learns):** given a noisy image, predict the noise that was added to it, so it can be subtracted back out. Repeating this prediction-and-subtraction step many times turns pure random noise into a realistic, brand-new image.

**Training:** the model (usually a U-Net or a transformer) sees millions of real images, each with a random amount of noise added, and learns to predict exactly that noise — which means it's implicitly learning what real images look like at every noise level.

**Generation:** start from pure random noise → denoise step by step → final image. A text prompt ("a cat with a computer") gets converted into an embedding that *conditions*, or steers, every single denoising step.

**Why it's popular:** high-quality, diverse outputs, and far more stable to train than the older GAN (Generative Adversarial Network) approach.
**The downside:** generation is slow, because it's many sequential steps — mitigated in practice by latent diffusion, faster samplers, and distillation.

**Analogy:** a sculptor chipping away at a marble block (the noise), guided by knowledge of what statues look like. The name itself comes from physics — diffusion is particles spreading randomly, like ink in water; the model learns to run that process backward.

## Tokenization

Tokenization is the process of converting raw text into a sequence of tokens.
- **Word-based tokenization** splits text into individual words.
- **Subword tokenization** (what real LLMs actually use — algorithms like **BPE** or **SentencePiece**) splits long or rare words into pieces: `"unbelievable" → ["un", "believ", "able"] → [403, 18762, 540]`.

Common words become a single token; rare words get split into several. **Tokens are not the same as words** — in English, a token is roughly ¾ of a word on average. You can experiment with this directly at `https://platform.openai.com/tokenizer`.

**Production insight:** non-English languages often need *more* tokens per word than English does — Hindi or Gujarati text, for example, typically costs noticeably more tokens (and therefore more money, and more of your context-window budget) than the equivalent English sentence. Worth keeping in mind for anything built around Indian-language input.

### Tokenizer files, in practice

A tokenizer is tied to one specific model — if you use the wrong tokenizer, the token IDs mean something different to the model, and you get garbage output. This is exactly why **Custom Model Import** (covered in the Customization file) requires you to upload the exact tokenizer files alongside the model weights. A typical Hugging Face–format model folder contains:

| File | Purpose |
|---|---|
| `tokenizer.json` | Full tokenizer: vocabulary (token↔ID), merge rules, pre-processing |
| `tokenizer.model` | SentencePiece binary tokenizer (Llama, Mistral, T5) |
| `tokenizer_config.json` | Tokenizer class, max length, and the **chat template** — how system/user/assistant turns get formatted into raw text |
| `special_tokens_map.json` | Special tokens like `<s>` (start), `</s>` (end), padding, unknown |
| `vocab.json` / `merges.txt` | Older BPE style (GPT-2) — vocabulary and merge rules kept as separate files |
| `config.json` | Model architecture (layers, hidden size) — ships alongside the tokenizer, not strictly part of it |
| `*.safetensors` | The actual model weights |

## Context Window

The context window is the number of tokens an LLM can "see" at once — system prompt, conversation history, any attached documents, and its own reply, all counted together. A larger context window means more information retained and more coherence, but it also demands more memory and processing power. In practice, this is usually the **first factor to check** when picking a model for a task: can it fit your whole document plus the conversation history?

## Embeddings — the basic idea

Embeddings turn content — text, images, audio — into **vectors**: arrays of numbers with high dimensionality, designed to capture many features of the input at once (semantic meaning, syntactic role, sentiment, and so on). The key property is that words or phrases with a semantic relationship end up with similar vectors — `dog`, `puppy`, and `cat` cluster near each other in vector space, while `houses` sits far away, even though none of those words share any letters in common. That's what makes "search or compare by meaning instead of by exact words" possible.

A full treatment of embeddings — including the cosine-similarity math and which embedding models Bedrock actually offers — lives in `04_bedrock_rag_and_knowledge_bases.md`, since that's where embeddings get used for real (RAG retrieval).

---

## Module Index

1. `00_genai_concepts_and_fundamentals.md` — this file
2. `01_bedrock_overview_and_model_playground.md` — what Bedrock is, playground configs, inference parameters, APIs
3. `02_bedrock_throughput_pricing_and_inference_profiles.md` — on-demand tiers, Provisioned Throughput, Reserved, Batch, cross-region
4. `03_bedrock_model_customization_and_fine_tuning.md` — SFT, CPT, Distillation, RFT, Custom Model Import, ML refresher
5. `04_bedrock_rag_and_knowledge_bases.md` — RAG, vector DBs, data sources, embeddings in practice
6. `05_bedrock_guardrails_agents_and_monitoring.md` — Guardrails, Agents, CloudWatch
7. `06_bedrock_model_evaluation.md` — automatic/human eval, ROUGE/BLEU/BERTScore/Perplexity, business metrics
8. `07_amazon_titan_and_nova_models.md` — Titan, Nova, Nova 2, Nova Forge
9. `08_pricing_and_cheatsheet.md` — consolidated exam cheat sheet
10. `09_bedrock_authentication_and_access.md` — API keys, IAM access keys, IAM roles, SigV4, and how credentials actually reach your code (EC2/Lambda/ECS/EKS/CI/on-prem)
11. `10_hands_on_and_production_notes.md` — living doc for your own console/API work beyond the course
