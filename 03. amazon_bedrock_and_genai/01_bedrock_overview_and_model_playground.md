# Amazon Bedrock — Overview & Model Playground

## What is Amazon Bedrock?

Amazon Bedrock is a fully-managed service for building Generative AI applications on AWS — there are no servers for you to manage. It's pay-per-use, offers a **unified API** across every model provider it hosts, and gives access to a wide array of Foundation Models (Anthropic, Meta, Amazon, Mistral, Cohere, Stability AI, DeepSeek, and more). Out of the box it includes RAG (via Knowledge Bases), LLM Agents, and Guardrails, plus security, privacy, governance, and Responsible AI features.

The important privacy point, and a frequent exam angle: **you keep control of your data.** Bedrock makes a private copy of the Foundation Model available only to you, which you can further fine-tune with your own data. None of your data is ever used to train the underlying base FM, and your data and custom models are never shared with the third-party model providers (Anthropic, Meta, etc.) whose models you're calling.

**The core flow:**

```
1. Select a model (e.g. Anthropic Claude)
2. Ask a question — in the Interactive Playground, or from your own app
3. Bedrock routes to the Foundation Model, optionally:
     ← fetching extra context from a Knowledge Base (RAG)
     ← running against a version you've fine-tuned with your own data (usually staged in S3)
4. Same Unified API, regardless of which model you picked
```

Knowledge Bases and fine-tuning are both *optional* enhancements layered on top of a base FM call — a plain `InvokeModel` call with no RAG and no fine-tuning is the simplest possible use of Bedrock.

### How to choose a base Foundation Model

Things worth weighing: model type, performance requirements, capabilities, constraints, compliance needs; level of customization available, model size, inference options, licensing terms; context window and latency; and whether you need a multimodal model (mixed input/output types). As a rule of thumb, smaller models are more cost-effective.

The course illustrates this with a comparison table across four very different model types:

| | Amazon Titan (Titan Text Express) | Llama (Llama-2 70b-chat) | Claude (Claude 2.1) | Stable Diffusion (SDXL 1.0) |
|---|---|---|---|---|
| Max tokens (context window) | 8K | 4K | 200K | 77 tokens/prompt |
| Features | High-performance text, 100+ languages | Large-scale tasks, dialogue, English | High-capacity text, multi-language | Image generation |
| Use cases | Content creation, classification, education | Text generation, customer service | Analysis, forecasting, document comparison | Ad/media image creation |
| Pricing (per 1K tokens) | In $0.0008 / Out $0.0016 | In $0.0019 / Out $0.0025 | In $0.008 / Out $0.024 | $0.04–0.08/image |

Worth being upfront about: this is an old teaching example — Claude 2.1 and Llama-2 70b are several generations behind what's actually in the Bedrock catalog today, and the pricing has moved on since. Use the table to learn the comparison *method* (context window vs. features vs. use case vs. price), not as current numbers. In practice, always check the live Bedrock model catalog and the [pricing page](https://aws.amazon.com/bedrock/pricing/) before picking a model ID or quoting a cost — the lineup changes almost monthly.

## The Bedrock Model Catalog

In the console, **Discover → Model catalog** is where you actually browse what's available. AWS labels everything in it a "Foundation Model," but it's really two distinct collections bundled under one screen, filterable by provider, modality, and task:

**Serverless models** — Claude, Llama, Mistral, Nova, Titan, Cohere, and the rest of the familiar Bedrock lineup. Fully managed: you call the API and pay per token (or buy Provisioned Throughput), exactly as described throughout this module.

**Bedrock Marketplace models** — over 100 more specialized or emerging models: enterprise models from IBM and Nvidia, Upstage's Solar Pro (tuned for Korean), EvolutionaryScale's ESM3 (protein research), and similar domain-specific entrants. These work differently: you **subscribe** to the model first, then **deploy it to an endpoint**, choosing an instance type and count (with auto-scaling available). Pricing is a software fee to the provider (sometimes zero) plus a hosting fee by instance type and count — you're paying for running servers, not per token, which is a much closer cost shape to Provisioned Throughput than to on-demand. Marketplace models are still called through the same standard Bedrock APIs, and the ones that support `Converse` work with Agents and Knowledge Bases just like serverless models do.

A genuine grey area worth knowing about: some catalog entries are embedding models or **rerank models** (models that re-sort retrieved search results by relevance — used in RAG, covered in the Knowledge Bases file) rather than general-purpose generative FMs. AWS still lists them in the same catalog, even though they don't "generate" text themselves.

**Not in the catalog at all:** your own **custom models** (fine-tuned, CPT, distilled, RFT) and **imported models** (via Custom Model Import) — both live in separate, private sections of the console, since they belong only to your account.

The one-line mental model: **Catalog = serverless FMs (managed, pay-per-token) + Marketplace models (subscribe, deploy to your own endpoint, pay for instances).**

## The Bedrock Playground

Bedrock splits into a **Chat/text playground** and an **Image playground**. Running a prompt in either is functionally identical to calling the API yourself — it maps directly to `InvokeModel`, `InvokeModelWithResponseStream`, `Converse`, or `ConverseStream`. Available options vary by model, since not every model supports every parameter.

| Setting | Notes |
|---|---|
| **Mode** | Chat (multi-turn, remembers history, supports system prompts + attachments) vs. single prompt/text (one prompt → one completion, no memory) |
| **Model selection** | Provider → Model → **Throughput** (on-demand / cross-region inference profile / Provisioned Throughput — full detail in the next file) |
| **System prompt** | Role/persona/context instructions for the whole conversation (chat mode only) |
| **Inference parameters** | Temperature, Top P, Top K (model-dependent), Max tokens, Stop sequences |
| **Reasoning / extended thinking** | Toggle plus a token budget, on reasoning-capable models (e.g. newer Claude) |
| **Guardrails** | Attach a Bedrock Guardrail to filter the prompt and/or the response |
| **Prompt caching** | Caches repeated input to cut cost and latency — best for large, repeated context like big documents or long system prompts reused across calls |
| **Streaming** | Output appears token-by-token. If streaming is on and the output trips a content-policy violation mid-stream, Bedrock discards the **entire** response, not just the offending part — a gotcha worth designing around in a real UI |
| **File/image attachments** | Chat mode, supported models only — ask questions about an attached PDF or image |
| **Compare mode** | Run the same prompt against multiple models side by side, each with its own independent configuration |
| **Model metrics** | After each run: latency, input token count, output token count, estimated cost |

The playground also has a "view API request" option, showing the exact equivalent `boto3` / AWS CLI call for whatever you just ran in the UI — a quick way to go from "I found the right settings by experimenting" straight to working code, instead of guessing parameter names.

## General LLM parameters (useful well beyond Bedrock)

These concepts aren't Bedrock-specific — they show up on every serious LLM platform (Bedrock, OpenAI, the Anthropic Console, etc.), so understanding them properly pays off outside the exam too.

Worth being precise about what category these actually belong to, since the word "parameters" gets reused loosely across three genuinely different things:

- **Learned parameters** — the weights and biases a model actually learns during training (the "7B" in "7B-parameter model"). These live inside the model file itself and only change through training or fine-tuning.
- **Training hyperparameters** — settings a human chooses *before* training starts: learning rate, number of layers, batch size, epochs. Covered in depth in the ML Refresher section of the Customization file, since that's where you'll actually set them.
- **Inference-time decoding (sampling) settings** — temperature, Top P, Top K, max tokens, stop sequences, frequency/presence penalties. This is the table below. They're not learned and don't touch the model's weights at all — you can change every one of them on a per-request basis, against the exact same deployed model, and they control nothing except *how a token gets picked* from the probability distribution the model already produced. API docs often just call these "parameters" too, which is where the confusion creeps in — but they're neither learned weights nor training settings.

| Parameter | What it does |
|---|---|
| **Model** | Which model to use — a trade-off between intelligence, speed, cost, and context length |
| **System prompt** | Instructions setting role, tone, and rules for the whole conversation |
| **Temperature** | Controls randomness. Low (0–0.3): focused, consistent, predictable — good for facts, code, extraction. High (0.8–1+): varied, creative — good for brainstorming or stories, but riskier |
| **Max tokens** | Ceiling on output length (1 token ≈ ¾ English word). Too low and the answer gets cut off mid-sentence — it's a limit, not a target length |
| **Top P (nucleus sampling)** | Samples only from the smallest set of tokens whose combined probability reaches P (e.g. 0.9). Lower = more conservative. Adjust temperature *or* Top P, not both at once |
| **Top K** | Only considers the K most likely next tokens. K=1 means always picking the single most likely token — fully deterministic |
| **Frequency penalty** | Penalizes a token in proportion to how many times it has already appeared, reducing repetition more and more with each repeat |
| **Presence penalty** | A flat, one-time penalty for any token that has appeared at all — pushes the model toward new topics rather than just reducing repeats |
| **Stop sequences** | Strings that halt generation immediately when produced (e.g. `"END"`) |
| **Seed** | Makes outputs reproducible — useful for testing and debugging |
| **Response format / structured output** | Force plain text, or valid JSON (optionally matching a schema) |
| **Tools / functions** | Define external functions (e.g. `get_weather(city)`) the model can call; your app executes them and returns the result. This is the foundation of Agents and of RAG integrations built outside Bedrock's managed Agent feature |
| **Extended thinking / reasoning effort / thinking budget** | How much the model reasons step-by-step before answering. More is better on hard tasks, but slower and uses more tokens |
| **Streaming** | Output appears token-by-token; the content itself is unchanged, just delivered incrementally |
| **Context window** | Total tokens (input + output) the model can handle in one call: system prompt + history + documents + reply, all counted together |

**Starting-point settings:** for factual, code, or extraction tasks, use temperature 0–0.3 with default Top P and sufficient max tokens. For creative tasks, use temperature 0.7–1.0, possibly with a small frequency penalty to avoid repetitive phrasing.

## Which API should you actually call?

| API | Use for |
|---|---|
| `InvokeModel` | Single request/response, model-specific request/response body format |
| `InvokeModelWithResponseStream` | Same as above, but streamed token-by-token |
| `Converse` | Unified chat-style API across models — one shape works for Claude, Nova, Llama, etc. |
| `ConverseStream` | Streamed version of `Converse` |

For new application code, prefer `Converse` / `ConverseStream` — it's the one that actually delivers the "unified API across providers" benefit Bedrock advertises. `InvokeModel` still requires you to know each model family's own request/response JSON shape.

### Converse, in practice

Launched May 2024, Converse exists specifically because the older `InvokeModel` API makes you learn a different request/response body for every provider — Claude's body shape doesn't look like Llama's, which doesn't look like Mistral's or Nova's. Converse standardizes all of that: write your code once against one shape, and switch models by changing only `modelId`. Bedrock translates behind the scenes.

A conversation is a list of **messages**, each with a `role` (`user` or `assistant`) and typed **content blocks** (text, image, document, video). Key request fields: `modelId` (model or inference profile ID), `messages`, `system` (system prompt), `inferenceConfig` (the standardized decoding settings — `maxTokens`, `temperature`, `topP`, `stopSequences`), `additionalModelRequestFields` (for non-standardized, model-specific settings Converse doesn't expose directly, like Top K on some models), `toolConfig` (tool/function-calling definitions), and `guardrailConfig` (attach a Guardrail directly in the API call, same as the playground toggle).

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")
response = client.converse(
    modelId="your-model-or-inference-profile-id",
    system=[{"text": "You are a helpful assistant."}],
    messages=[{"role": "user", "content": [{"text": "Explain IAM roles briefly."}]}],
    inferenceConfig={"maxTokens": 500, "temperature": 0.5},
)
print(response["output"]["message"]["content"][0]["text"])
```

A detail that trips people up the first time they build multi-turn chat: **Converse is stateless.** Bedrock does not remember anything between calls. For every new turn, you append the assistant's last reply plus the new user message to the `messages` list and resend the *entire* conversation history — there's no server-side session to lean on (an app-level session ID is a separate, higher-level concept used by `RetrieveAndGenerate` on Knowledge Bases, not by Converse itself). Bedrock also doesn't retain the text, images, or documents you send after generating the response — nothing is stored on AWS's side between calls.

Other Converse capabilities worth knowing: standardized tool use across providers, document inputs with optional **citations**, prompt-caching breakpoints, reasoning/extended-thinking output on supported models, and passing an **S3 URI** instead of raw bytes for large files (the calling role needs `s3:GetObject` on that object). Feature support still varies by underlying model — Converse standardizes the *shape* of the call, not every model's actual capabilities.

**When to reach for which:** `Converse`/`ConverseStream` is the default for chat and text generation, especially whenever you want to switch models or compare them side by side. `InvokeModel` is still necessary for model-specific features Converse doesn't expose, and for non-chat model types entirely — embedding models and image-generation models don't go through Converse at all.

### A permissions gotcha: Converse has no IAM action of its own

AWS reuses the name **InvokeModel** for two different things, and it's an easy mix-up: the **API operation** your code calls (`InvokeModel`, `Converse`, etc.) versus the **IAM action** named in a policy. There is no separate `bedrock:Converse` permission.

| API operation you call | IAM action it actually requires |
|---|---|
| `InvokeModel` | `bedrock:InvokeModel` |
| `Converse` | `bedrock:InvokeModel` |
| `InvokeModelWithResponseStream` | `bedrock:InvokeModelWithResponseStream` |
| `ConverseStream` | `bedrock:InvokeModelWithResponseStream` |

In other words, `bedrock:InvokeModel` really means "run non-streaming inference on this model," regardless of which API shape you used to call it, and `bedrock:InvokeModelWithResponseStream` means "run streaming inference." The security upside: denying `bedrock:InvokeModel` on a model blocks it through **both** `InvokeModel` and `Converse` — there's no bypass by switching which API you call. To fully block a model, deny both actions. Full IAM/auth mechanics for Bedrock — access keys, service-specific API keys, roles, and how credentials actually reach your running code — are covered in `09_bedrock_authentication_and_access.md`.
