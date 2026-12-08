# Amazon SageMaker — Overview & Positioning

## What problem SageMaker actually solves

Building a machine learning model from scratch is normally a scattered, multi-tool mess: one tool to explore and clean data, a separate notebook environment to experiment, hand-provisioned servers (with the right CPU/GPU) to train on, more infrastructure to host the trained model for predictions, and yet another set of tools to watch whether that model is still accurate once it's live. **Amazon SageMaker AI** is AWS's answer to that mess — a fully managed service that puts the entire machine learning workflow (collect and prepare data → build and train a model → deploy it and monitor its predictions) into one platform, so a data scientist or ML engineer doesn't have to personally stitch together and operate all of that infrastructure.

A concrete course example makes the shape of this clear: predicting someone's AWS exam score from historical data (years of IT experience, years of AWS experience, hours spent on the course, past passing scores). Feature engineering turns raw historical records into structured input columns, those features train a model, and the trained model then takes someone *new's* inputs (3 years in IT, 1 year on AWS, 10 hours on the course) and predicts a score — all inside SageMaker, without you provisioning a single training server by hand.

**A naming note worth getting straight immediately:** in December 2024, AWS renamed the classic, all-in-one "Amazon SageMaker" to **Amazon SageMaker AI** — a pure rename with no functional change; every API, CLI command, and console URL kept working exactly as before. The name "SageMaker" on its own now more often refers to the *broader* platform AWS has been building around it, including **SageMaker Unified Studio** — a newer, separate product that brings SageMaker AI's ML capabilities together with AWS's data/analytics services (EMR, Glue, Athena, Redshift, MWAA) and Bedrock into one combined workspace. Unified Studio doesn't replace SageMaker AI — most of SageMaker AI's own capabilities are *also* available inside Unified Studio — but certain things (RStudio, Canvas, real-time collaborative spaces, Feature Store) are currently still Studio-classic-only features. For exam purposes and for this whole module, "SageMaker" means SageMaker AI — the ML build/train/deploy platform — unless a note says otherwise.

## Where SageMaker sits relative to Bedrock and the AWS Managed AI Services

This is one of the single most useful mental models for the whole AI Practitioner exam, since candidates constantly confuse "when do I use which AWS AI offering":

| | Amazon Bedrock | AWS Managed AI Services (Rekognition, Comprehend, Textract, etc.) | Amazon SageMaker AI |
|---|---|---|---|
| What you get | API access to pre-trained Foundation Models (LLMs, image models) from multiple providers | A single pre-built model for one specific task — already trained, no customization of the model itself | A full platform to build, train, tune, deploy, and monitor **your own** custom models |
| How much ML expertise you need | Low — prompt engineering, maybe light fine-tuning | Lowest — call an API, get a result | Highest — you (or your data scientists) design the actual modeling approach |
| Customization depth | Fine-tune/distill/RFT an existing FM; can't invent a new architecture | Essentially none — some services accept custom labels/training data within a fixed task shape (e.g. Rekognition Custom Labels) | Full control — your own algorithm, your own architecture, your own training data and process |
| Typical use case | "I need a chatbot / content generator / RAG system on top of an LLM" | "I need to extract text from documents" or "detect faces in images" — a known, common task | "I need a model that predicts something genuinely specific to my business that no off-the-shelf service covers" |

The practical decision rule: reach for a **Managed AI Service** first if your exact task already exists as a pre-built API (it almost always will, for common tasks — see `07. aws_managed_ai_services/`). Reach for **Bedrock** when the task is fundamentally generative/language-based and a Foundation Model is the natural fit. Reach for **SageMaker** only when you genuinely need a custom model that neither of the above can give you — which is also, not coincidentally, the most expensive and highest-effort of the three options. SageMaker JumpStart (covered in `02_sagemaker_training_and_tuning.md`) blurs this line a little, since it lets you deploy pre-trained Foundation Models through SageMaker too — but the underlying positioning still holds: SageMaker is the platform for cases where you're doing real model-building work yourself.

## The end-to-end workflow, as SageMaker frames it

SageMaker's own framing of its job is three repeating phases:

```
Collect & Prepare  →  Build & Train  →  Deploy & Monitor
     (data)              (model)          (predictions)
```

Every feature covered across this module slots into one of these three phases — Data Wrangler and Feature Store live in "Collect & Prepare" (`01_sagemaker_studio_and_data_preparation.md`); built-in algorithms, training jobs, Automatic Model Tuning, and JumpStart live in "Build & Train" (`02_sagemaker_training_and_tuning.md`); the four inference options and Canvas live in "Deploy" (`03_sagemaker_deployment_and_inference.md`); and Pipelines, Model Registry, Model Monitor, Model Cards, and Model Dashboard live in "Monitor"/governance (`04_sagemaker_mlops_and_governance.md`). Clarify and Ground Truth (`05_sagemaker_clarify_and_ground_truth.md`) cut across more than one phase — bias/explainability checks happen both before and after deployment, and labeling happens before training.

## Built-in algorithms (a quick orientation)

Before reaching for a custom architecture, SageMaker ships a library of built-in, pre-implemented algorithms you can point straight at your data without writing any model code — useful for common, well-understood problem shapes:

- **Supervised** — linear regression and classification; k-Nearest Neighbors (KNN) for classification.
- **Unsupervised** — Principal Component Analysis (PCA, for reducing the number of features); k-means (for finding natural groupings in data); anomaly detection.
- **Textual** — NLP tasks like summarization.
- **Image processing** — classification, object detection.
- **DeepAR** — a forecasting algorithm specifically for time-series data (demand forecasting, for instance), built on a Recurrent Neural Network (RNN) under the hood — worth knowing by name since it's the one built-in algorithm the course calls out individually, precisely because time-series forecasting is common enough in business use cases to deserve its own purpose-built tool rather than a generic regression.

You're never locked into these — SageMaker fully supports bringing your own algorithm in a custom container, or your own training script against an open-source framework (PyTorch, TensorFlow, scikit-learn, and others all have managed SageMaker containers ready to go). The built-in library exists purely to save you from implementing well-known algorithms yourself when your problem genuinely fits one of them.

## A worthwhile security feature: Network Isolation mode

Worth knowing as a standalone fact, since it's the kind of specific, testable detail that shows up in exam questions: SageMaker job containers (training or processing jobs) can run in **Network Isolation mode**, which blocks *all* outbound network access for that container — it can't even reach Amazon S3. This matters for genuinely sensitive workloads (regulated industries, proprietary training data) where you need a hard guarantee that nothing inside the training job can exfiltrate data over the network, intentionally or via a compromised dependency.

---

## Module Index

1. `00_sagemaker_overview_and_positioning.md` — this file
2. `01_sagemaker_studio_and_data_preparation.md` — SageMaker Studio / Unified Studio, Data Wrangler, Feature Store, MLFlow
3. `02_sagemaker_training_and_tuning.md` — training jobs, Automatic Model Tuning, JumpStart
4. `03_sagemaker_deployment_and_inference.md` — the four inference types, SageMaker Canvas
5. `04_sagemaker_mlops_and_governance.md` — Pipelines, Model Registry, Model Monitor, Model Cards, Model Dashboard, Role Manager
6. `05_sagemaker_clarify_and_ground_truth.md` — Clarify (bias/explainability), bias type definitions, Ground Truth (labeling, RLHF)
7. `06_pricing_and_cheatsheet.md` — consolidated exam cheat sheet
