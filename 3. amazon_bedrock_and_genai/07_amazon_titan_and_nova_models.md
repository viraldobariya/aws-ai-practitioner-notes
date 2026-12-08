# Amazon Titan & Amazon Nova Models

Titan and Nova are Amazon's own in-house model families, as opposed to the third-party models hosted on Bedrock — Claude, Llama, Mistral, Cohere, Stability AI, and others.

## Amazon Titan (first generation, 2023)

Titan Text (Express, Lite, Premier) handled text generation and is now mostly legacy. Titan Text Embeddings came in two versions — V2 is still widely used today, and is the default embedding model for Bedrock Knowledge Bases and RAG. Titan Multimodal Embeddings combines image and text into one shared vector space, and the Titan Image Generator handles image generation (standard-quality 1024×1024 images price out around $0.01 each).

## Amazon Nova — generation 1 (December 2024)

The "understanding" models form a ladder by capability and cost: **Nova Premier** is the most capable multimodal model, built for complex reasoning and also serving as the best teacher model for distillation; **Nova Pro** is highly capable and multimodal, offering the best balance of accuracy, speed, and cost for a wide range of tasks; **Nova Lite** is very low-cost and multimodal, fast at processing image, video, and text input; **Nova Micro** is text-only, with the lowest latency and lowest cost of the family.

On the creative side, **Nova Canvas** handles state-of-the-art image generation and **Nova Reel** handles state-of-the-art video generation. For speech, **Nova Sonic** provides real-time, conversational speech-to-speech understanding and generation across multiple languages.

The positioning is straightforward: think of Nova as AWS's own alternative to ChatGPT or Claude — fast, cost-effective, enterprise-ready, and accessible through Amazon Bedrock with the same unified API as every other Bedrock model.

## Amazon Nova 2 (announced at re:Invent, December 2025)

Nova 2 brings new models and capabilities aimed at more complex AI apps — interactive chatbots, document and video analysis, AI agents — with up to 1M tokens of context and advanced reasoning on some models.

| Model | Status | What it is |
|---|---|---|
| Nova 2 Lite | Generally available | Fast, cost-effective reasoning model for everyday workloads (text, images, video, documents). Gives developers control over thinking effort, and includes built-in tools — a code interpreter, web grounding, remote MCP tool support — plus up to a 1M token context window. Supervised fine-tuning is available in both Bedrock and SageMaker, while full/CPT-style training is SageMaker-only. Available via global cross-region inference in multiple locations |
| Nova 2 Pro | Preview only | AWS's most intelligent reasoning model, built for highly complex multi-step tasks, and the best teacher model for distillation in the Nova 2 line. Access is currently limited to Nova Forge early-access customers |
| Nova 2 Sonic | Generally available, limited regions | Speech-to-speech model for real-time conversational AI. Live in US East (N. Virginia), US West (Oregon), Asia Pacific (Tokyo), and Europe (Stockholm) |
| Nova 2 Omni | Preview / restricted access | The first Nova model built for full multimodal generation — reasoning across text, image, video, and speech while natively generating text and images. Access is via Nova Forge |
| Nova 2 Multimodal Embeddings | — | A state-of-the-art multimodal embedding model spanning text, image, video, and audio in one shared vector space, built for agentic RAG and semantic search |

Both Lite and Pro include web grounding and code execution capabilities out of the box.

**Nova Forge** is an enterprise service for building your own frontier-level custom models from Nova checkpoints, reportedly priced at $100,000 per year. Since this is a brand-new (December 2025) program, it's worth re-verifying the exact price against the current AWS pricing page before quoting it to anyone — enterprise program pricing is exactly the kind of thing that gets renegotiated or restructured early on.

The Nova lineup updates often, so treat this table as a snapshot rather than a permanent reference — always check the live Bedrock model catalog before committing to a specific Nova model ID in production code.

## An illustrative legacy comparison table

| | Amazon Titan (Titan Text Express) | Llama (Llama-2 70b-chat) | Claude (Claude 2.1) | Stable Diffusion (SDXL 1.0) |
|---|---|---|---|---|
| Max tokens | 8K | 4K | 200K | 77 tokens/prompt |
| Use cases | Content creation, classification, education | Text generation, customer service | Analysis, forecasting, document comparison | Ad/media image creation |
| Pricing (per 1K tokens) | In $0.0008 / Out $0.0016 | In $0.0019 / Out $0.0025 | In $0.008 / Out $0.024 | $0.04–0.08/image |

Same caveat as in the Overview file: this table uses old models — Claude 2.1 and Llama-2 70b are several generations stale — and exists purely to teach the comparison method, not current fact. Don't memorize these specific numbers; check the live catalog instead.

## Why the Titan/Nova vs. third-party distinction matters

A few practical reasons this distinction is worth holding onto: pricing and licensing structures differ meaningfully between Amazon's own models and third-party ones, since there's no third-party licensing term to navigate on the Amazon side. Nova models are often the ones that support on-demand inference for custom or fine-tuned versions, an exception called out explicitly in the Customization file, where most other providers still require Provisioned Throughput for a fine-tuned model. And distillation, in AWS's own examples, almost always uses a Nova-family teacher-student pair (Nova Premier or Nova 2 Pro down to Nova Micro or Lite), simply because Amazon controls the whole pipeline for its own models.
