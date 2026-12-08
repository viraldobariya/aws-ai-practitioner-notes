# Bedrock Pricing & Exam Cheat Sheet

One-page recap of this whole module, in the style you've used for ECS/ECR/EKS. Read the other files for the full explanations — this is the cram sheet.

## The pricing mental model

```
3 ways to PAY            ×          2 places it RUNS
──────────────                      ──────────────────
On-Demand                           In-region
  ├─ Standard tier                  Cross-region inference profile
  ├─ Priority tier (+75%)             ├─ Geographic (us./eu./apac.)
  ├─ Flex tier (-50%)                 └─ Global (global., ~10% cheaper than geo-standard)
  └─ Reserved tier (fixed $/1K TPM, 1-3mo term)
Provisioned Throughput (model-units/hr)   ← ALWAYS single-region, never cross-region
Batch (~50% off, async, 24h window, S3 in/out)
```

## Billing units — what you actually get charged for

| Thing | Billed by |
|---|---|
| Text models | Per input token **and** per output token |
| Embedding models | Per **input** token only (no output — there's no generated text) |
| Image models | **Per image generated** |
| Fine-tuning job | Training tokens × epochs, **plus** monthly storage per custom model |
| Provisioned Throughput | Per **Model Unit**, per **hour** (no-commit / 1-month / 6-month rates) |
| Reserved tier | Per **1,000 tokens-per-minute**, billed **monthly**, 1- or 3-month term |
| Batch | Same token-based pricing as on-demand, at ~50% discount |

## Things that do NOT affect price

- Temperature, Top P, Top K — zero cost impact.
- Streaming on/off — same cost either way, just delivery method differs.

## Things that DO affect price

- **Number of input/output tokens — the #1 driver.**
- Model size/family (smaller is usually cheaper, varies by provider).
- Which tier/technique you choose (Standard vs Priority vs Flex vs Reserved vs Provisioned).
- Commitment term on Provisioned Throughput / Reserved (longer term = cheaper per hour).

## Model Improvement Techniques — cost order (exam favorite)

1. **Prompt Engineering** — cheapest, no training.
2. **RAG** — external knowledge, no FM weight changes.
3. **Instruction-based Fine-tuning** — FM weights change, needs compute.
4. **Domain Adaptation Fine-tuning (CPT)** — most intensive compute.

## Choosing throughput — quick table

| Situation | Choice |
|---|---|
| Learning / prototyping | On-demand Standard (or Flex) |
| Production, moderate variable traffic | On-demand Standard + cross-region profile |
| Latency-critical, user-facing | Priority tier (± cross-region) |
| Very high, steady volume | Provisioned Throughput / Reserved |
| Fine-tuned custom model (where required) | Provisioned Throughput |
| Large offline/bulk jobs | Batch |
| Strict data residency | In-region or **geographic** profile (never global) |

## Exam gotchas / things that are easy to mix up

- **Reserved tier ≠ Provisioned Throughput.** Reserved = newer, part of the 4 on-demand-style service tiers, billed per 1K TPM/month. Provisioned Throughput = older, billed per Model Unit/hour, required for most fine-tuned/custom model deployments.
- **Flex tier ≠ Batch inference.** Flex is still a **synchronous**, single API call (just deprioritized + cheaper). Batch is **asynchronous**, bulk, S3-in/S3-out, 24h window.
- **Cross-region inference ≠ extra charge.** No routing surcharge; priced by the **source** region. Global profiles are actually ~10% *cheaper* than geographic-standard.
- **Provisioned Throughput is always single-region** — inference profiles (cross-region) currently don't support it.
- **Embedding models are billed on input tokens only** — there's no "output" to bill for.
- **Image models are billed per image**, not per token.
- **RAG vs. fine-tuning:** RAG = what the model *knows* (external data, no weight change). Fine-tuning = how the model *behaves* (weights change).
- **SFT vs. RFT vs. Distillation vs. CPT — what you hand Bedrock:**
  - SFT → prompt + correct answer
  - RFT → prompt + reward function (+ optional reference data, never seen by the model)
  - Distillation → prompts only (teacher writes the answers)
  - CPT → raw unlabeled text
- **ROUGE = summarization/recall. BLEU = translation/precision. BERTScore = semantic meaning. Perplexity = raw next-token prediction quality.**
- **Guardrails are not Bedrock-only** — the `ApplyGuardrail` API works with self-hosted models and even third-party models (OpenAI, Gemini) outside Bedrock entirely.
- **Agents ≠ one-shot RAG.** RAG retrieves once, up front. An Agent can retrieve/act **multiple times, adaptively**, in a reasoning loop (Action Groups + Knowledge Bases + chain-of-thought steps → Final Response).
- **Three different things all get called "parameters."** Learned weights/biases (what the model *is*) vs. training hyperparameters — learning rate, epochs, batch size (chosen *before* training) vs. inference-time decoding settings — temperature, Top P, Top K (chosen *per request*, against an already-trained model, zero effect on price).
- **`Converse` has no IAM action of its own.** It needs `bedrock:InvokeModel`; `ConverseStream` needs `bedrock:InvokeModelWithResponseStream` — same actions as the older `InvokeModel`/`InvokeModelWithResponseStream` calls. Deny the action, not the API name, to actually block a model.
- **Model Catalog = two different things.** Serverless models (managed, pay-per-token) vs. Bedrock Marketplace models (subscribe, then deploy to your own endpoint, pay for instance hosting — closer to Provisioned Throughput's cost shape than to on-demand).
- **RAG evaluation has two separate modes** — retrieve-only (is *search* the problem?) vs. retrieve-and-generate (is the full answer the problem?). Diagnosing which one is broken before changing anything saves you from blaming the wrong component.
- **Prefer IAM roles + STS over long-term access keys/API keys** for any production Bedrock call — see `09_bedrock_authentication_and_access.md` for exactly how a credential reaches EC2, Lambda, ECS, EKS, CI, or an on-prem server.
- **Explicit metadata filters (from app code) vs. implicit filters (model-generated from the question)** — use explicit for anything access-control-related (multi-tenant `customer_id`, per-user permissions); implicit can simply fail to generate a filter if the field descriptions don't match the user's wording, and should never be trusted for security.
- **Vector search can't aggregate.** "Total/average/top-N across many rows" needs a structured data Knowledge Base (SQL via Redshift) — a vector KB will confidently compute a wrong answer from whatever 5 chunks it happened to retrieve, with no error.
- **`numberOfResults` is a count, not a quality bar.** Retrieve always returns up to k chunks even if every one of them is a bad match (low score) — pair it with a score threshold, reranking, and a strict "only answer from context" prompt, or an off-topic question returns a confidently wrong answer instead of "I don't know."
- **A Knowledge Base does not auto-sync on its own** — an S3 file change does nothing until an ingestion job actually runs (scheduled, or event-triggered via EventBridge + Lambda).
- **"Bedrock Agents" (the Action-Groups/chain-of-thought mechanism in `05_bedrock_guardrails_agents_and_monitoring.md`) is now "Agents Classic,"** in maintenance mode since June 2026 and closed to new customers — the concepts still matter for understanding agentic behavior, but new builds should target **Bedrock AgentCore** instead. Amazon Kendra and the original Amazon Q Business are in the same maintenance-mode boat (see modules 5 and 7).

## Related files in this module

1. `00_genai_concepts_and_fundamentals.md`
2. `01_bedrock_overview_and_model_playground.md`
3. `02_bedrock_throughput_pricing_and_inference_profiles.md`
4. `03_bedrock_model_customization_and_fine_tuning.md`
5. `04_bedrock_rag_and_knowledge_bases.md`
6. `05_bedrock_guardrails_agents_and_monitoring.md`
7. `06_bedrock_model_evaluation.md`
8. `07_amazon_titan_and_nova_models.md`
9. `08_pricing_and_cheatsheet.md` — this file
10. `09_bedrock_authentication_and_access.md`
11. `10_hands_on_and_production_notes.md`
