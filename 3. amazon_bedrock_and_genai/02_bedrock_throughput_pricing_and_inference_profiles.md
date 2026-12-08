# Bedrock Throughput Modes, Inference Profiles & Pricing Mechanics

Throughput is about **how model capacity is supplied to you**. It affects cost, speed, rate limits, reliability, and data location — not output quality. There are really two separate questions bundled under "throughput": **(A) how you pay for capacity**, and **(B) where the request physically runs**.

## How you pay

### On-Demand (pay per token)

The default mode: charged per input/output token, drawing from a shared capacity pool with other customers. It has quotas — requests-per-minute and tokens-per-minute — and exceeding them (or hitting high regional demand) produces throttling errors. On-demand works with both base models and custom models.

Inside on-demand there are now four service tiers:

| Tier | What it's for | Billing | Notes |
|---|---|---|---|
| **Standard** | Default, consistent performance for everyday tasks | Standard rate per token | Baseline for every comparison below |
| **Priority** | Latency-sensitive, mission-critical, user-facing (e.g. customer chatbots) | Standard rate + ~75% premium | Up to ~25% better output-tokens/sec on most supporting models, enhanced SLA, reduced throttling risk |
| **Flex** | Non-urgent, latency-tolerant work: model evaluations, summarization, multi-step agentic workflows, dev/test | ~50% discount vs. Standard | Processed *after* Standard requests during high traffic — expect longer latency at peak |
| **Reserved** | Predictable, guaranteed tokens-per-minute (TPM) capacity for mission-critical steady workloads | Fixed price per 1K TPM, 1- or 3-month term, billed monthly | A newer (2025) addition to the tier menu — see the callout below on how it differs from Provisioned Throughput |

AWS's own guidance: start with Standard; move non-urgent/dev-test work to Flex; move latency-critical production paths to Priority. Not every model supports every tier.

### Provisioned Throughput

Provisioned Throughput buys **dedicated capacity** for a specific model, measured in Model Units (MUs) — each MU guarantees a certain tokens-per-minute throughput. It's paid per hour, per model unit, regardless of actual usage, essentially like renting a dedicated server. Commitment options are no-commitment (most expensive hourly rate), 1-month, and 6-month (cheapest per hour) — real example rates for Cohere Command run $49.50/hr with no commitment, down to $39.60/hr at 1 month, down to $23.77/hr at 6 months. For Anthropic models, this pricing isn't published at all — you have to go through your AWS account team.

Provisioned Throughput works with base, fine-tuned, and custom models. Use it when you have high steady traffic (cheaper than per-token at scale, no throttling risk), need predictable performance, or are running a custom fine-tuned model — historically the *only* way to deploy a fine-tuned model, though some newer models (Amazon Nova, notably) now support on-demand inference for custom/fine-tuned versions too.

**Don't confuse the Reserved tier with Provisioned Throughput** — both let you reserve capacity ahead of time, but they're structurally different products that currently coexist side by side, and it's an easy mix-up to make in both the exam and real production planning:

| | Reserved (tier) | Provisioned Throughput |
|---|---|---|
| Unit billed | Per 1,000 tokens-per-minute | Per Model Unit, per hour |
| Term | 1 or 3 months | No commitment, 1 month, or 6 months |
| Positioning | Newest of the 4 on-demand-style service tiers (Standard/Flex/Priority/Reserved) | Older, separate mechanism — historically the only way to deploy fine-tuned/custom models |
| Works with | Base models | Base, fine-tuned, and custom models |

AWS's own pricing pages list both at once without clearly stating whether Reserved is meant to eventually replace Provisioned Throughput for base models. As of this writing, treat them as two different things, and check the console for which one a given model actually offers.

### Batch inference

Batch isn't a playground option — it's for non-urgent bulk jobs, like classifying 100,000 documents overnight. It runs about 50% cheaper than on-demand Standard, for select models, and is asynchronous: the output lands as a single file in Amazon S3, with a 24-hour processing window. Don't confuse Batch with the Flex tier — Flex is still a synchronous, single API call, just deprioritized and cheaper; Batch is asynchronous, bulk, S3-in/S3-out.

## Where the request runs

### In-region

Processed only in the region you called (e.g. `ap-south-1`, Mumbai). Simplest, strictest data control — but limited to that region's own capacity, and some newer models may not be available in every region.

### Cross-region inference (via inference profiles)

With a cross-region inference profile, Bedrock routes your request to a region with spare capacity. **Geographic profiles** (prefix `us.`, `eu.`, `apac.`) keep processing inside one geography, for data-residency needs; **global profiles** (prefix `global.`) can route to any supported commercial AWS region worldwide. The **source region** is where you send the request; the **destination region** is where Bedrock actually processes it.

There's no extra routing charge — pricing follows the source region — and global profiles actually run about 10% cheaper than geographic-standard pricing. The throughput ladder runs global cross-region > geographic cross-region > single in-region, so global profiles give the highest effective rate limits, better absorb traffic spikes, and provide built-in failover.

Many newer models (including recent Claude) are offered *only* via inference profiles. Calling the plain base model ID directly can throw a `ValidationException` saying on-demand throughput isn't supported for that model — the fix is to use the prefixed inference-profile ID instead. There's also an IAM/SCP gotcha worth remembering: your policy must allow the Bedrock inference action (e.g. `bedrock:InvokeModel*`) in *every* destination region the profile can route to, not just your source region, or requests fail.

On security: data stays on the AWS network (never the public internet) and is encrypted in transit between regions. CloudTrail logs every cross-region call in the source region, and the `additionalEventData.inferenceRegion` field tells you where it was actually processed. The global profile is supported for on-demand inference, batch inference, Agents, model evaluation, prompt management, and prompt flows.

### How paying and running combine

Cross-region works only with on-demand — Provisioned Throughput is always single-region. AWS's own docs state inference profiles currently don't support Provisioned Throughput:

| | In-region | Cross-region (geo/global) |
|---|---|---|
| On-demand (Standard/Flex/Priority/Reserved) | ✅ | ✅ |
| Provisioned Throughput | ✅ (only option) | ❌ |
| Batch inference | ✅ | ✅ |

The reason is straightforward: provisioned capacity is physically reserved in one region, while cross-region works by borrowing *shared* spare capacity out of the pay-per-token pool — there's no shared pool left to borrow from once you've carved out dedicated capacity. The mental model: decide on-demand vs. provisioned first; only if on-demand, decide in-region vs. geographic vs. global. With Provisioned Throughput, the region is fixed the moment you purchase it.

## Choosing throughput — decision table

| Situation | Choice |
|---|---|
| Learning / prototyping | On-demand Standard (or Flex) |
| Production, moderate variable traffic | On-demand Standard + cross-region profile |
| Latency-critical, user-facing | Priority tier (± cross-region) |
| Very high, steady volume | Provisioned Throughput / Reserved |
| Fine-tuned custom model (where required) | Provisioned Throughput |
| Large offline/bulk jobs | Batch inference |
| Strict data residency | In-region or geographic profile (never global) |

## Pricing mechanics

Text models are charged per input/output token. Embedding models are charged per input token only — there's no output text to bill for. Image models are charged per image generated. The number of input/output tokens is the main cost driver by far; model size matters too (smaller is usually cheaper, varies by provider), and temperature, Top K, and Top P have zero impact on price.

### Model improvement techniques, by cost order

An exam-favorite ordering, and a genuinely useful mental model for real projects too:

1. **Prompt Engineering** — no model training needed, no additional compute.
2. **Retrieval-Augmented Generation (RAG)** — uses external knowledge so the FM doesn't need to "know everything"; still no FM weight changes, no additional compute for the model itself.
3. **Instruction-based Fine-tuning** — the FM is fine-tuned with specific instructions; requires additional compute.
4. **Domain Adaptation Fine-tuning** (a.k.a. Continued Pre-Training) — the model is trained on a domain-specific dataset; requires intensive compute.

This is the same shape as the customization spectrum covered in the next file — prompting, then RAG, then fine-tuning/training, with cost and effort rising at each step. In practice, prompting plus RAG is enough for most real use cases, and it's far cheaper than reaching for fine-tuning.

### Cost-savings cheat sheet

On-demand is great for unpredictable workloads with no long-term commitment. Batch gives up to ~50% off. Provisioned Throughput is usually *not* a cost-saving measure — it exists to reserve guaranteed capacity, not to spend less. Temperature, Top K, and Top P have no pricing impact at all. A smaller model is usually cheaper, but that varies by provider. And the number of input/output tokens remains the main cost driver, full stop.

### Illustrative example rates

Useful for understanding the mechanics, not for quoting real numbers: Stability AI image models mostly run $0.07 or less per image (Fast Upscale $0.03, Outpaint $0.06, Conservative Upscale $0.40, Creative Upscale $0.60); Titan Image Generator standard-quality 1024×1024 runs $0.01/image (1,000 images = $10). Provisioned Throughput for Cohere Command runs $49.50 / $39.60 / $23.77 per MU-hour across no-commitment / 1-month / 6-month terms.

These are real numbers as of this research, but Bedrock pricing changes often — always check the [live pricing page](https://aws.amazon.com/bedrock/pricing/) before quoting a cost to anyone or sizing a production budget.
