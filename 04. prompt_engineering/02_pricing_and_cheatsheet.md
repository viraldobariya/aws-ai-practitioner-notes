# Prompt Engineering — Exam Cheat Sheet

## The four prompt components

| Component | What it is |
|---|---|
| Instructions | The task itself — what to do, how to do it |
| Context | Background that frames the task (audience, situation) |
| Input data | The actual content to act on |
| Output indicator | Expected format, length, structure |

## Techniques — quick recall

| Technique | One-line definition |
|---|---|
| Zero-shot | Task given with no examples — relies on the model's general knowledge |
| One-shot | Exactly one worked example given |
| Few-shot | Multiple worked examples given, to guide style/structure |
| Chain-of-thought | Task broken into explicit reasoning steps ("think step by step") |
| RAG (as a prompting technique) | Relevant external data inserted into the prompt before asking |
| Negative prompting | Explicitly states what to *avoid* including or doing |

## Settings that shape output vs. settings that shape speed

| Affects **output content** | Affects **latency** |
|---|---|
| Temperature, Top P, Top K | Model size, model family, input token count, output token count |
| System prompt, stop sequences, max length | — |

**Exam gotcha:** temperature, Top P, and Top K affect **what** gets generated, never **how fast**. Same zero cost-impact rule applies to them too (see the Bedrock pricing cheat sheet) — these three settings are "free" in both latency and price.

## Temperature / Top P / Top K at a glance

| Setting | Low value | High value |
|---|---|---|
| Temperature | Conservative, focused, repetitive | Diverse, creative, less coherent |
| Top P | Narrow token pool → coherent | Broad token pool → varied, creative |
| Top K | Few candidate tokens → coherent | Many candidate tokens → varied, creative |

## Prompt Management vs. Bedrock Flows

| Feature | What it's for |
|---|---|
| Prompt Management | Build, version, test, and deploy reusable prompts; invoke a saved prompt by ARN |
| Bedrock Flows (formerly Prompt Flows) | Visual builder chaining prompts, models, Knowledge Bases, and Guardrails into a multi-step pipeline |

## Prompt injection — two layers of defense, not one

1. **Template-wording level** (this module): add an explicit instruction telling the model to ignore any content in a user-supplied slot that tries to redirect or override the original task.
2. **Guardrails level** (Bedrock module, `05_bedrock_guardrails_agents_and_monitoring.md`): the **Prompt Attack** content-filter category, enforced as a managed policy independent of any single prompt's wording.

Don't treat #1 as sufficient on its own in production — it reduces risk, Guardrails is the layer that actually holds up against a determined attacker.

## Cross-references into the Bedrock module

- Full inference-parameter table (temperature, Top P, Top K, frequency/presence penalty, seed, structured output, tools) → `03. amazon_bedrock_and_genai/01_bedrock_overview_and_model_playground.md`
- Full RAG/Knowledge Base mechanics (vector DBs, chunking, retrieval tuning) → `03. amazon_bedrock_and_genai/04_bedrock_rag_and_knowledge_bases.md`
- Guardrails' Prompt Attack filter and the other five policies → `03. amazon_bedrock_and_genai/05_bedrock_guardrails_agents_and_monitoring.md`
- Why generation is non-deterministic (next-token prediction) → `03. amazon_bedrock_and_genai/00_genai_concepts_and_fundamentals.md`

## Files in this module

1. `00_prompt_engineering_fundamentals.md` — what prompt engineering is, the four components, negative prompting, performance settings, latency
2. `01_prompt_engineering_techniques_and_templates.md` — zero/one/few-shot, chain-of-thought, RAG as a technique, prompt templates, Prompt Management/Flows, prompt injection
3. `02_pricing_and_cheatsheet.md` — this file
