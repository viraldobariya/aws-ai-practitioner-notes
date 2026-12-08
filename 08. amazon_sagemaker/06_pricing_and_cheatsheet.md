# SageMaker — Exam Cheat Sheet

One-page recap of this module — read the other files for full explanations.

## The one diagram to remember

```
Collect & Prepare  →  Build & Train  →  Deploy & Monitor
(Data Wrangler,         (built-in algos,     (4 inference types,
 Feature Store)          AMT, JumpStart)      Canvas, Model Monitor)
```

## Where SageMaker sits vs. Bedrock vs. Managed AI Services

| | Bedrock | Managed AI Services | SageMaker |
|---|---|---|---|
| What you get | API to pre-trained FMs | One pre-built model for one task | Full platform to build your own model |
| Effort/expertise needed | Low–medium | Lowest | Highest |
| When to reach for it | Generative/LLM tasks | Your exact task already exists as an API | Nothing off-the-shelf covers your need |

## Naming: SageMaker AI vs. SageMaker Unified Studio

- **SageMaker AI** = the renamed (Dec 2024) classic SageMaker — same APIs, same console URLs, just a new name. This module is about SageMaker AI.
- **SageMaker Unified Studio** = a separate, broader product combining SageMaker AI with Glue/Athena/Redshift/EMR/MWAA/Bedrock in one workspace. Most SageMaker AI capability is also in Unified Studio — but RStudio, Canvas, real-time collaborative spaces, and Feature Store are currently Studio-classic-only.

## The four inference types — quick table

| Type | Latency | Max payload | Use for |
|---|---|---|---|
| Real-time | ms–seconds | 25 MB | Live user-facing predictions |
| Serverless | ms–seconds | 4 MB | Sporadic traffic, tolerates cold starts |
| Asynchronous | near-real-time | 1 GB | Large payloads, longer processing, S3 in/out |
| Batch transform | minutes–hours | 100 MB/invocation | Whole-dataset bulk predictions, S3 in/out |

## One-line definitions — the feature list

| Feature | One-line job |
|---|---|
| SageMaker Studio | Unified IDE for the whole ML workflow |
| Data Wrangler | Prepare/clean/transform tabular & image data, feature engineering, SQL support |
| Feature Store | Central, reusable, discoverable repository of engineered features |
| MLflow on SageMaker | Managed experiment tracking servers |
| Automatic Model Tuning (AMT) | Auto-searches hyperparameters against an objective metric, with early stopping |
| JumpStart | Pre-trained FM/CV/NLP model hub + pre-built solution templates |
| Canvas | No-code ML — ready-to-use AI-service models + AutoML (Autopilot) |
| Pipelines | CI/CD for ML — Processing/Training/Tuning/AutoML/Model/ClarifyCheck/QualityCheck steps |
| Model Registry | Catalog, version, and approve models before deployment |
| Model Monitor | Detects quality drift on a **deployed** model, continuous or scheduled |
| Model Cards | Documentation: intended use, risk rating, training details |
| Model Dashboard | Account-wide view of all models + threshold violations |
| Role Manager | Least-privilege IAM roles per ML persona |
| Clarify | Bias detection + model explainability + FM evaluation |
| Ground Truth | Human data labeling + RLHF human-feedback collection |
| Ground Truth Plus | Same, but AWS-managed expert labeling workforce |
| DeepAR | Built-in time-series forecasting algorithm (RNN-based) |
| Network Isolation mode | Job container gets **zero** outbound access, not even S3 |

## Bias types — don't blur these together

- **Sampling bias** — unrepresentative training data → fix with data augmentation for imbalanced classes.
- **Measurement bias** — the collection/instrumentation itself was flawed.
- **Observer bias** — the human collecting/interpreting data brought their own bias in.
- **Confirmation bias** — mostly a human-decision-making bias, not a model-output bias.

## Exam gotchas / easy to mix up

- **Model Monitor vs. Model Dashboard vs. Model Cards** — Monitor = ongoing production quality tracking on one model. Dashboard = account-wide view across *all* models + threshold violations. Cards = static documentation of intended use/risk for one model.
- **JumpStart vs. Bedrock Marketplace** — same underlying models in many cases (a "Bedrock Ready" JumpStart model can be registered into Bedrock); JumpStart deploys onto infrastructure *you* provision and own, Bedrock Marketplace is the same models through Bedrock's managed API.
- **Canvas's "ready-to-use models" aren't Canvas's own** — they're Rekognition/Comprehend/Textract, surfaced no-code.
- **Real-time vs. Serverless inference** — both are low-latency; the real difference is cost shape (always-on vs. pay-for-sporadic-use) and cold-start tolerance, not raw latency.
- **AMT saves money two ways** — not just "finds better hyperparameters faster," but specifically **early-stopping** kills bad configurations before they finish burning compute.
- **Ground Truth → RLHF** — Ground Truth collects the human preference data; that data becomes the reward signal for Reinforcement Fine-Tuning-style training (see `03. amazon_bedrock_and_genai/03_bedrock_model_customization_and_fine_tuning.md`).
- **SageMaker AI is a rename, not a new service** — same APIs/console URLs as the old "Amazon SageMaker." Don't assume a feature changed just because the name did.

## Related files in this module

1. `00_sagemaker_overview_and_positioning.md`
2. `01_sagemaker_studio_and_data_preparation.md`
3. `02_sagemaker_training_and_tuning.md`
4. `03_sagemaker_deployment_and_inference.md`
5. `04_sagemaker_mlops_and_governance.md`
6. `05_sagemaker_clarify_and_ground_truth.md`
7. `06_pricing_and_cheatsheet.md` — this file
