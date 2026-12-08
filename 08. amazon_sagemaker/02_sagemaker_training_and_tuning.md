# SageMaker Training, Tuning & JumpStart

## Training jobs, in practice

A SageMaker training job takes your algorithm (built-in, or your own script/container), your training data location (almost always S3), and a choice of instance type (CPU for lighter workloads, GPU for deep learning), and runs the actual training on fully managed infrastructure that spins up for the job and tears back down afterward — you're billed only for the compute-seconds actually used, not for a server you had to keep running yourself. This is the same underlying mechanism whether you're using a built-in algorithm (see the list in `00_sagemaker_overview_and_positioning.md`) or bringing your own training script against an open-source framework — SageMaker's managed training containers exist for PyTorch, TensorFlow, scikit-learn, Hugging Face, and others, so "bring your own model" doesn't mean "manage your own GPU cluster."

A cost lever worth knowing by name: SageMaker training jobs can run on **Spot Instances**, the same spare-EC2-capacity mechanism covered in the AWS fundamentals / EC2 material, at substantial savings over on-demand pricing — appropriate for training jobs specifically because they're usually not latency-sensitive and can tolerate being interrupted and resumed from a checkpoint, unlike a live inference endpoint.

## SageMaker Automatic Model Tuning (AMT)

Manually guessing good hyperparameter values (learning rate, number of layers, regularization strength, and so on — the ML Refresher section in `03. amazon_bedrock_and_genai/03_bedrock_model_customization_and_fine_tuning.md` covers what hyperparameters actually are) is slow and easy to get wrong in a way that quietly wastes money on training runs that were never going to produce a good model. **Automatic Model Tuning** automates this search: you define an **objective metric** (what "better" means for this model — accuracy, F1, RMSE, whatever fits the task), and AMT automatically chooses the hyperparameter ranges to search, the search strategy, the maximum runtime for the whole tuning job, and an early-stopping condition that kills clearly-underperforming runs before they finish wasting compute.

The real value proposition is exactly that cost angle: AMT isn't just "saves you time," it specifically protects you from paying for a long training run on a configuration that was never going to be competitive — the early-stopping piece is what turns "try a lot of hyperparameter combinations" from an expensive brute-force search into something that stays affordable.

## SageMaker JumpStart

JumpStart is SageMaker's own model hub — a large, built-in catalog of pre-trained Foundation Models (sourced from Hugging Face, Meta, Stability AI, Databricks, and others), plus computer-vision and NLP models, and even **pre-built end-to-end ML solution templates** for common business problems (demand forecasting, credit-risk prediction, fraud detection, computer vision pipelines).

JumpStart gives you two distinct starting points:

- **ML Hub (individual models)** — browse public and proprietary foundation models, experiment with a model before committing, customize the selected model with your own dataset without training from scratch, then deploy it with full control over the deployment options (instance type, auto-scaling, networking) — this path runs **on SageMaker infrastructure you provision and own**.
- **ML Solutions (full templates)** — browse pre-built solution templates (deployed via AWS CloudFormation) for a named business use case, each including example datasets, customize for your own data, and deploy the whole solution with a few clicks.

### How JumpStart relates to Bedrock's Model Catalog

This is a genuinely useful cross-reference, since both services now overlap: models you deploy through JumpStart can be registered into **Amazon Bedrock** if their model card is flagged **"Bedrock Ready"** — once registered, you call them through the same Bedrock API used for every other Bedrock model, and Bedrock's own features (Knowledge Bases, Guardrails) work against them too. Under the hood, Bedrock's **Marketplace** models (see `03. amazon_bedrock_and_genai/01_bedrock_overview_and_model_playground.md`) are themselves managed by SageMaker AI — so the practical mental model is: JumpStart is the "browse, customize, and deploy onto infrastructure you control" experience, while Bedrock Marketplace is "the same underlying models, but accessed through Bedrock's managed API and feature set instead." One operational gotcha worth remembering if you deploy a JumpStart model yourself and later want to use it via Bedrock: JumpStart disables outbound network access by default on deployed models, and a model has to be redeployed with network access disabled in order to actually be usable through Bedrock.
