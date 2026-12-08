# Bedrock Model Customization & Fine-Tuning

## The customization spectrum

```
Prompt Engineering  →  RAG  →  Fine-tuning / Training
(cheapest, fastest)     (external knowledge,      (changes model weights,
                         no FM changes)             most expensive)
```

Often prompting plus RAG is enough, and it's far cheaper than anything below. The key distinction to hold onto through this whole file: fine-tuning changes the model's **behavior**; RAG changes what the model **knows**.

## The common training workflow

Availability of each technique depends on the base model and region — always check the console's "Custom models" page first. The general shape of every customization job looks like this:

1. Prepare data as **JSONL** (one JSON object per line) and upload it to Amazon S3.
2. Create an IAM service role that lets Bedrock read your training data and write outputs.
3. Create a model customization job — console: *Custom models → Customize model*; API: `CreateModelCustomizationJob` — specifying the base model, technique, data location, and hyperparameters (epochs, batch size, learning rate).
4. Bedrock trains on AWS-managed infrastructure; you never touch a GPU directly.
5. Outputs (training/validation loss metrics) land in S3, and a new custom model with its own ARN appears in the console.
6. You deploy it via Provisioned Throughput, or on-demand for the subset of models that support it (Amazon Nova custom models, for example).

Cost is billed by tokens processed in the training data times the number of epochs, plus a monthly storage fee per custom model. On privacy: training data and custom models are never used for Bedrock's own service improvement, and are never shared with third-party model providers like Anthropic or Meta.

## Supervised Fine-Tuning (SFT)

SFT uses labeled prompt-and-ideal-completion pairs to adjust the base model's weights so it performs a specific task better. The course's own minimal example:

```json
{"prompt": "Who is Stéphane Maarek?",
 "completion": "Stéphane Maarek is an AWS instructor who dedicates his time to make the best AWS courses so that his students can pass all AWS certification exams with flying colors!"}
```

A more realistic use case: an Indian insurance company has 2,000 past claim emails (written in a mix of English and Hinglish) paired with the correct structured output — policy number, claim type, amount, urgency — and fine-tunes on that so the model reliably emits the exact JSON the downstream claims system expects.

The data format is the classic `{"prompt": "...", "completion": "..."}` pair for older models; newer models like Nova use a conversational format instead (system/user/assistant turns). The job supports `customizationType="FINE_TUNING"`, and an optional validation file lets you detect overfitting — if validation loss starts rising while training loss keeps falling, that's your signal to stop.

SFT is usually cheaper than other fine-tuning routes: less intense computation, usually less data required. It still needs experienced ML engineers to prepare the data, run the job, and evaluate the result, and running the resulting fine-tuned model is more expensive than base on-demand — you either run it on-demand per-token (if the model supports that for custom models) or buy Provisioned Throughput.

**Real-world use cases:** a chatbot with a specific persona, tone, or purpose; training on more up-to-date information than the base model saw; training on exclusive or private data (your own historical emails, support tickets); targeted tasks like categorization or accuracy scoring.

SFT is the right call for consistent output formats, tone or brand voice, classification, and well-defined repetitive tasks — it's the wrong tool for teaching the model new *facts*, which is what RAG or Continued Pre-Training are for.

### Why fine-tuning is even needed: instruction tuning and the stages behind every chat model

It's worth understanding *why* SFT exists as a step at all, since it explains the "base" vs. "instruct"/"chat" model naming you'll see constantly in the catalog. A **base model** — straight out of pretraining, where it only ever learned to predict the next word over a huge pile of text — doesn't actually behave like an assistant. Given the prompt `"Write a summary of this article:"`, a base model is just as likely to continue with *another instruction* or random web-like text as it is to actually summarize anything, because "continue this text plausibly" is literally all it learned to do.

**Instruction tuning** is exactly SFT, just specifically on **instruction → good response** pairs, and deliberately covering many different task types at once (summarizing, translating, Q&A, coding, classifying, step-by-step reasoning) so the model learns the general *skill* of following instructions, not just one narrow task:

```json
{"instruction": "Summarize the text in one sentence.",
 "input": "AWS IAM roles provide temporary credentials...",
 "output": "IAM roles let workloads get short-lived AWS credentials without storing keys."}
```

The loss is computed only on the response tokens, not the instruction — the model is being taught to *answer*, not to repeat prompts back. Known datasets/approaches built this way include Google FLAN, Stanford Alpaca, and Databricks Dolly.

Put together, a modern chat model usually goes through three stages: **(1) Pretraining** on massive raw text → a base model with broad knowledge but no instruction-following behavior; **(2) Instruction tuning (SFT)** → the model starts actually following instructions; **(3) Preference tuning (RLHF or DPO)** → further shapes responses toward what people judge as better, safer, and more helpful, usually using human preference comparisons between candidate responses. This is exactly why you see both a "base" and an "instruct"/"chat" version of the same model family — the chat version went through stages 2 and usually 3, the base version stopped after stage 1. Companies doing their own SFT on Bedrock are effectively repeating stage 2 on their own domain data — their own formats, terminology, and tasks (ticket classification, claims extraction, and so on).

One more technique worth knowing by name: **Parameter-Efficient Fine-Tuning (PEFT)**, most commonly **LoRA** (Low-Rank Adaptation) — instead of updating every one of the model's weights, you train a small set of newly added parameters while the original weights stay completely frozen. It's dramatically cheaper and faster than full fine-tuning, and is what makes fine-tuning large models commercially viable at all; Bedrock's own SFT jobs are, in practice, usually running a PEFT-style technique under the hood rather than true full-parameter retraining.

## Continued Pre-Training (CPT)

CPT uses large amounts of raw, unlabeled domain text to improve general domain knowledge rather than a specific task, and you can keep retraining as new data arrives. A pharma company, for example, might train on decades of research reports, trial documents, and regulatory filings full of internal acronyms and compound codes — often followed up with an SFT pass to shape task-specific behavior.

The data format here is just `{"input": "raw text..."}` — no labeled answers at all. The job uses `customizationType="CONTINUED_PRE_TRAINING"`, and the model learns via plain next-word prediction on your corpus, the same mechanism as its original pretraining. CPT was first launched for Amazon Titan Text.

Worth flagging: Bedrock's native support for CPT has narrowed over time. For **Amazon Nova 2**, CPT is offered via **SageMaker AI**, not directly inside Bedrock — don't assume every current model supports Bedrock-native CPT; check per model. CPT is the right tool for jargon-heavy specialized domains — legal, medical, finance, engineering.

## Model Distillation

Distillation transfers a large **teacher** model's capability into a smaller, cheaper **student** model for one specific use case. You pick the teacher and student (generally from the same model family) and supply only prompts — not answers. An e-commerce company with millions of monthly support queries, for example, might distill a large Nova model into Nova Micro or Nova Lite, getting near-identical quality at much lower cost and latency.

The data is just prompts, or historical invocation logs from production use of the teacher model. The process runs in two automated stages: first, Bedrock generates diverse, high-quality teacher responses via data synthesis (sometimes augmenting your prompts with variations); then it runs SFT on the student model using that synthetic dataset. You never write the answers yourself — Bedrock automates both steps.

In numbers: distillation can run up to ~75% less expensive than the original model, at the cost of a decrease in accuracy — often an acceptable trade for the win on cost and speed. It's the right tool when a big model's quality already works, but cost or latency at volume needs to come down.

## Reinforcement Fine-Tuning (RFT)

RFT replaces labeled input-output pairs with a **reward function** that scores response quality — useful when success criteria are clear and checkable, but labeled "ideal" examples are scarce or requirements keep evolving. You provide the training prompts and define the reward function: for **objective tasks**, that's plain code running in AWS Lambda (does this generated query run and return the right answer?); for **subjective tasks**, that's another model acting as a judge, given evaluation instructions or a rubric.

A concrete example: a fintech wants English-to-SQL for its schema — `"total UPI transactions above ₹10,000 last month by state"`. A reward Lambda runs the generated query against a test database: 1.0 for a correct result, 0.5 for a query that runs but is wrong, 0 for one that fails outright.

The course's chatbot example illustrates the judge-model approach well. Given the prompt *"My app is running very slowly"* and judge instructions to *have empathy and run diagnostics with the user*:
- `"Restart the app"` — superficial, no diagnosis — scores **5.0**.
- `"That sounds frustrating. Can you tell me when it started and what you were doing?"` — empathetic, diagnostic, efficient — scores **9.0**.
- `"Please open a support ticket and attach logs A, B, C"` — pushes work onto the user, breaks conversational flow — scores **2.0**.

The model gets nudged, iteratively, toward generating more responses like the 9.0 one. Mechanically: Bedrock samples several candidate answers per prompt, the reward function scores each one, and model weights update to favor higher-scoring response patterns. AWS claims roughly 66% average accuracy gains over base models — treat that as AWS's own marketing number, since it will vary heavily by task.

**On the data you actually provide:** you still supply a set of prompts, but not ideal answers. Each record is a prompt plus optional reference info the grader uses — an expected-result hash, a test database name — and critically, the model itself never sees that reference, only the reward function does:

```json
{"messages": [{"role": "user", "content": "Total UPI transactions above ₹10,000 last month, grouped by state"}],
 "reference": {"expected_result_hash": "a91f3c...", "db": "test_payments"}}
```

For subjective tasks — "write a polite reply to an angry customer" — the reference can be skipped entirely, scored instead by an LLM-as-judge against a rubric. RFT usually needs fewer prompts than SFT (hundreds to a few thousand), since each prompt gets reused across multiple sampled answers, and the real effort shifts to reward design.

Two production-grade traps worth knowing before you try this for real: **reward hacking**, where a reward checking only "is this valid JSON" can end up rewarding perfectly valid but *empty* JSON — always check multiple criteria at once (correctness, format, length), and **prompt-difficulty mismatch**, where prompts that are too easy score 1.0 across the board and prompts that are too hard score 0 across the board, either way giving the model no learning signal. The sweet spot is prompts where the model *sometimes* succeeds.

## What you provide, by technique

| Technique | You provide |
|---|---|
| SFT | Prompt + exact correct answer |
| Distillation | Prompts only (teacher model writes the answers) |
| RFT | Prompts + a reward function (+ optional reference data) |
| CPT | Raw unlabeled text |

## Custom Model Import

Custom Model Import brings a model you customized *outside* Bedrock — in SageMaker AI, or on your own GPUs — into Bedrock for inference. A healthtech startup, for example, might fine-tune an open-source Llama model on its own GPUs, import it into Bedrock, and immediately get Guardrails and Knowledge Bases "for free" through the same Bedrock API.

In practice, you upload Hugging Face–format files to S3 — weights, config, and the tokenizer files described in `00_genai_concepts_and_fundamentals.md` — then create an import job. There are real constraints: weights must be FP32, FP16, or BF16 (FP32 gets converted to BF16 internally), quantized models aren't supported at all, only certain architectures are supported (Llama, Mistral, Mixtral, Qwen, GPT-OSS, and a few others), embedding models aren't supported for import (a separate category entirely), and it's limited to certain regions. Imported models are served on-demand — pay for use, no time commitment.

## Choosing a technique

| Situation | Technique |
|---|---|
| Consistent format/tone/behavior; you have labeled examples | SFT |
| Need deep domain fluency; you have lots of raw documents | CPT (often followed by SFT) |
| A big model works but is too costly/slow at your volume | Distillation |
| Easy to *check* an answer, hard to *write* example answers | RFT |
| Already customized the model outside Bedrock | Custom Model Import |

## ML Refresher: Parameters, Hyperparameters, Epochs, Batch Size, Learning Rate

This part is generic machine learning, not an AWS API — but it's exactly what sets you up to misconfigure a fine-tuning job (and silently pay more while overfitting) if you don't have a feel for it.

### Parameters vs. hyperparameters

**Parameters** are the internal numbers a model *learns* from data during training — they're what the model "knows," and nothing else. In the simplest case, `y = wx + b`, **w** (slope) and **b** (intercept) are parameters; in a neural network, **weights** (how strongly one neuron influences the next) and **biases** (a shift applied to each neuron's output) play the same role at enormous scale. Training is a loop: the model predicts something, a **loss function** measures how wrong it was, **gradient descent** nudges every parameter a tiny bit to reduce that error, and this repeats millions of times. So when a model is described as "7B" or "70B parameters," that's literally how many of these learned numbers it has — more parameters can capture more complex patterns, but also demand more data, memory, and compute to train and run.

**Hyperparameters** are the opposite: settings a human chooses *before* training even starts, and that training never changes on its own — learning rate, number of layers, batch size, number of epochs. These are exactly the knobs described below, and exactly what you're setting (directly or indirectly) when you configure a Bedrock customization job.

This distinction matters because a third, completely separate category gets casually lumped in with "parameters" in everyday API talk: **inference-time decoding settings** like temperature, Top P, and Top K. Those aren't learned (not parameters) and aren't chosen before training (not hyperparameters) — they're chosen per API call, against an already-fully-trained model, and only affect how the next token gets *sampled* from a probability distribution the model already computed. The full breakdown of that third category, including why it deserves its own name, lives in `01_bedrock_overview_and_model_playground.md`.

### Epochs, batch size, learning rate

**Definitions:** an **epoch** is one full pass through the entire training dataset. **Batch size (B)** is the number of examples processed before one weight update. A **step** (or iteration) is one weight update — one batch. The **learning rate (η)** is the size of each weight update.

```
Steps per epoch = ceil(N / B)          N = number of training examples
Total steps     = Epochs × ceil(N / B)
Examples seen   = Epochs × N
```

Example: with N=2,000, B=8, and 3 epochs, that's 250 steps per epoch → 750 total updates, with each example seen 3 times.

The underlying update, for reference:

```
θ_new = θ_old − η × ∇L(θ)
∇L (mini-batch) = (1/B) × Σ ∇L_i
```

where θ is the model's weights and ∇L is the gradient of the loss.

On intuition: a learning rate that's too high overshoots — loss jumps or explodes; one that's too low makes training slow or gets it stuck. LLM fine-tuning typically uses tiny rates, around 1e-5 to 1e-4. A larger batch size gives smoother gradients and better GPU utilization, but uses more memory and produces fewer updates per epoch — the "linear scaling rule" says doubling batch size can justify raising the learning rate somewhat. More epochs generally fit the data better, but risk overfitting — watch the validation loss, and if it starts rising while training loss keeps falling, stop. LLM fine-tuning typically uses 1–5 epochs. Warmup steps ramp the learning rate up from near zero over the first few steps, to avoid damaging the pretrained weights with too large an early update.

The direct link back to Bedrock cost: tokens billed = training tokens × epochs, so doubling epochs doubles your bill, independent of whether it actually helps.
