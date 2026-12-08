# SageMaker MLOps & Governance

Once a model is trained and deployed, a separate set of problems shows up: how do you build, test, and ship *many* models repeatably instead of hand-running each step; how do you know which model version is actually running where; and how do you prove — to an auditor, a regulator, or just your own team six months later — what a model was supposed to do and whether it's still doing it. This file covers the tools SageMaker gives you for exactly that.

## SageMaker Pipelines — CI/CD for machine learning

A SageMaker Pipeline automates the whole build → train → deploy workflow as a defined, repeatable sequence — the ML equivalent of a CI/CD pipeline for application code. The value is the same as CI/CD anywhere: you can build, train, test, and deploy hundreds of models without manual steps, iterate faster, and get a repeatable, auditable mechanism instead of someone clicking through the console the same way (hopefully) every time.

A pipeline is composed of **Steps**, each performing one specific task. Step types worth knowing by name: **Processing** (data preprocessing/feature engineering), **Training** (train a model), **Tuning** (hyperparameter optimization — i.e. an Automatic Model Tuning job as one pipeline step), **AutoML** (automatically train a model, Autopilot-style), **Model** (create or register a SageMaker model), **ClarifyCheck** (run drift checks against a baseline for data bias, model bias, or model explainability — tying directly into SageMaker Clarify, covered in the next file), and **QualityCheck** (drift checks against a baseline for data quality or model quality). The full list of supported step types is longer than this — check the AWS docs when actually building one — but these are the ones that come up constantly, because they're the ones that turn a pipeline from "just automation" into something that actively *gates* a deployment on the model still being good and still being fair.

## SageMaker Model Registry

A centralized repository for tracking, managing, and versioning trained models: catalog every model you've produced, manage model versions, attach metadata to a model (which dataset trained it, which metrics it hit), and manage **approval status** — so a pipeline can require a human (or an automated QualityCheck/ClarifyCheck step) to approve a model version before it's allowed to deploy. This is also the hand-off point from Canvas or Studio into a more formal MLOps process — a model built in Canvas registers here just like one trained through a Pipeline.

## SageMaker Model Monitor

Model Monitor watches a deployed model's quality **in production**, either continuously or on a schedule, and alerts you when it detects deviation from expected quality — the classic example being **drift**: a loan-approval model that was accurate at launch gradually starts approving loans for applicants with credit scores it shouldn't be approving, because the real-world population it's scoring has quietly shifted away from what it was trained on. The point of catching this automatically is that drift is invisible from the outside until it's already caused real damage — nothing about calling the endpoint looks different; the model still returns confident answers, they're just increasingly wrong. An alert from Model Monitor is the signal to go fix the underlying data and retrain, not to assume the model is fine because it hasn't thrown an error.

## ML Governance: Model Cards, Model Dashboard, Role Manager

Three related but distinct governance tools, usually discussed together:

- **SageMaker Model Cards** — essential documentation attached to a model: its intended uses, risk ratings, and training details, in one place. The point is making "what is this model supposed to be used for, and what shouldn't it be used for" answerable by reading a document, not by asking whoever happens to remember building it.
- **SageMaker Model Dashboard** — a centralized, console-accessible portal to view, search, and explore every model in your account at once — which models are actually deployed for inference, and critically, which models are **violating thresholds** you've set for data quality, model quality, bias, or explainability. This is the governance-level view across your whole model fleet, as opposed to Model Monitor's per-model, in-production quality tracking.
- **SageMaker Role Manager** — defines IAM roles scoped to specific ML personas (a data scientist's role looks different from an MLOps engineer's role), so access control follows what a given type of practitioner actually needs to do, rather than everyone sharing one broad role.

Put together, these three answer three different governance questions: Model Cards answer *"what is this model for"*, Model Dashboard answers *"which of my models need attention right now"*, and Role Manager answers *"who should be allowed to do what to these models in the first place."*

**Production insight:** Model Cards in particular matter more than they might seem to at first glance — in a regulated industry (lending, healthcare, insurance), "what was this model's intended use and what are its known limitations" is frequently the first question an auditor or regulator asks, and having it already documented per-model, rather than reconstructed under time pressure after an incident, is the actual value these governance tools deliver day to day. This whole topic also connects directly forward to `09. responsible_ai_security_compliance_governance/`, once that module is written — governance tooling here is the practical, SageMaker-specific implementation of the broader Responsible AI principles covered there.
