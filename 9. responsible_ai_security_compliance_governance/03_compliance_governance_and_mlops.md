# Compliance, Governance & MLOps

## What makes a workload "regulated"

Some industries carry an extra layer of compliance obligation — financial services, healthcare, and aerospace are the course's own named examples. Concretely, that might mean reporting regularly to federal agencies, or producing a regulated outcome like a mortgage or credit decision that has to be explainable and auditable by law. The plain-language test: **if you need to comply with a regulatory framework — audits, archival requirements, special security requirements — you have a regulated workload**, and that changes what level of governance, documentation, and explainability you need to build in from day one, not bolt on afterward.

## Why AI specifically makes compliance harder

A few structural reasons AI systems are harder to govern than traditional software:

- **Complexity and opacity** — it's genuinely difficult to audit *how* a system arrived at a given decision, especially with large neural networks.
- **Dynamism and adaptability** — AI systems change over time (through retraining, fine-tuning, or drift) rather than staying static the way a traditional rules engine does, so a compliance sign-off from six months ago may no longer reflect current behavior.
- **Emergent capabilities** — a system can develop capabilities nobody explicitly designed in, which is a genuinely new kind of risk traditional software audits were never built to catch.
- **Unique risks** — algorithmic bias (a model perpetuating bias baked into non-representative training data) and human bias (the people who build the system introducing their own bias into its design), privacy violations, and misinformation.
- **Algorithm accountability** — the expectation that algorithms should be transparent and explainable, which is now showing up directly in regulation — the EU's Artificial Intelligence Act, and various US state- and city-level regulations — specifically to promote fairness, non-discrimination, and human rights.

## AWS's own compliance posture

AWS maintains **over 140 security standards and compliance certifications**, spanning frameworks including NIST (the US National Institute of Standards and Technology), ENISA (the EU Agency for Cybersecurity), ISO, AWS's own SOC reports, HIPAA, GDPR, and PCI DSS. This matters practically because it means you're very often not building compliance from zero — you're inheriting AWS's own certified infrastructure compliance and then layering your own application-level and data-level compliance on top of it (see the Shared Responsibility Model in the next file for exactly where that line sits).

## Building a governance program in practice

A realistic governance framework, in the order it typically gets stood up:

1. **Establish an AI Governance Board or Committee** — representatives from legal, compliance, data privacy, and AI subject-matter experts, not just engineering.
2. **Define roles and responsibilities** — oversight, policy-making, risk assessment, and decision-making authority, explicitly assigned rather than assumed.
3. **Implement policies and procedures** covering the entire AI lifecycle, from data management through model deployment and ongoing monitoring.

Once that board exists, the actual governance work splits into a few concrete strategies:

- **Policies** — principles and guidelines covering data management, model training, output validation, safety, human oversight, intellectual property, bias mitigation, and privacy protection.
- **Review cadence** — a clear, scheduled timeline (monthly, quarterly, annually), involving subject-matter experts, legal/compliance teams, *and* end-users, not just the engineering team that built the model.
- **Review strategies** — technical reviews (model performance, data quality, algorithm robustness) paired with non-technical reviews (policy alignment, responsible AI principles, regulatory requirements), plus defined testing/validation procedures before any new model goes live, and a clear decision-making framework for acting on review results.
- **Transparency standards** — publishing information about models, training data, and key decisions made; documenting limitations, capabilities, and intended use cases; and maintaining real feedback channels for end-users and stakeholders to raise concerns.
- **Team training requirements** — training staff on relevant policies and bias-mitigation practices, encouraging cross-functional collaboration, and ideally running an actual training/certification program rather than a one-time onboarding email.

## Data governance specifically

Data governance is the part of this that's easy to underweight, since it's less visible than model-level controls, but it's where most real compliance failures actually originate:

- **Governance structure and roles** — a data governance council, with clearly defined data stewards, data owners, and data custodians, and ongoing training/support for the AI/ML practitioners who touch that data day to day.
- **Data sharing and collaboration** — formal data-sharing agreements for secure internal sharing, and data virtualization/federation so teams can get access to data without anyone having to give up ownership of it.
- **Data lifecycle concepts worth knowing by name:** data lifecycles (collection → processing → storage → consumption → archival), data logging (tracking inputs, outputs, performance metrics, and system events), data residency (where data is actually processed and stored — driven by regulation, privacy requirements, and the proximity of compute to data), data monitoring (quality, anomaly detection, data drift), data analysis (statistical analysis, visualization, exploration), and data retention (balancing regulatory requirements, the value of historical data for retraining, and plain storage cost).
- **Data lineage** — source citation (attributing and acknowledging where data came from, along with its license or terms of use), documenting data origins (how it was collected, cleaned, curated, and transformed), and cataloging (organizing and documenting datasets so they're findable later). The whole point of lineage work is transparency, traceability, and accountability — being able to answer "where did this training example actually come from" months or years after the fact.

## The Generative AI Security Scoping Matrix

A framework specifically for classifying how much ownership your organization actually has over a given GenAI application, into five scopes running from low to high ownership:

| Scope | Name | What it means | Example |
|---|---|---|---|
| 1 | Consumer App | Using a public GenAI service as-is | ChatGPT, Midjourney |
| 2 | Enterprise App | Using an app or SaaS product that happens to have GenAI features | Salesforce Einstein GPT, Amazon Q Developer |
| 3 | Pre-trained Models | Building your own app on top of a versioned base model | Amazon Bedrock base models |
| 4 | Fine-tuned Models | Fine-tuning a model on your own data | Amazon Bedrock customized models, SageMaker JumpStart |
| 5 | Self-trained Models | Training a model entirely from scratch on your own data | Amazon SageMaker |

Security, governance, and compliance obligations all scale up as you move from Scope 1 to Scope 5 — at Scope 1 you're trusting someone else's entire stack; at Scope 5 you own every decision, and every risk, yourself. The underlying concerns that cut across all five scopes: Governance & Compliance, Legal & Privacy, Risk Management, Controls, and Resilience.

## Phases of a machine learning project

This is the same lifecycle backbone that Responsible AI governance has to wrap around — worth knowing as a sequence, not just a list:

```
Business Problem
      ↓
ML Problem Framing
      ↓
Data Collection & Preparation  ←─┐ (data/feature augmentation loops back in here)
      ↓                          │
Feature Engineering              │
      ↓                          │
Model Training & Parameter Tuning│
      ↓                          │
Model Evaluation ── "Are business goals met?" ── No ──→ add new data and retrain ─┘
      ↓ Yes
Model Testing & Deployment
      ↓
Monitoring & Debugging ──→ Predictions
```

## MLOps

MLOps makes sure models aren't just developed once, but are deployed, monitored, and retrained *systematically and repeatedly* — it's the ML-specific extension of DevOps, built around the same cadence of regularly shipping and validating changes. The key principles: **version control** (data, code, and models, so any of the three can be rolled back independently if something goes wrong), **automation** of every stage (data ingestion, preprocessing, training, and beyond), **continuous integration** (testing models consistently, not just once before launch), **continuous delivery** (of the model itself into production), **continuous retraining**, and **continuous monitoring**.

A concrete MLOps pipeline shape, matching the course's own diagram, runs through four linked pipelines: a **Data Pipeline** (data preparation, feeding a Data Repository) → a **Building and Testing Pipeline** (model build → model evaluation → model selection, feeding a Code Repository and a Model Repository) → a **Deployment Pipeline** → a **Monitoring Pipeline**, which feeds learnings back to the start of the cycle. The direct link back to governance: every one of these pipeline stages is also a natural checkpoint for a Responsible AI or compliance review — model evaluation is where bias/toxicity checks belong, and the monitoring pipeline is where Model Monitor and A2I (from `00_responsible_ai_fundamentals.md`) actually plug in.
