# Responsible AI, Security, Compliance & Governance — Cheat Sheet

## Core vocabulary, pinned down

- **Responsible AI** = is this system's *behavior* trustworthy, fair, and safe across its whole lifecycle?
- **Security** = can someone unauthorized get at the system, its data, or its infrastructure? (confidentiality, integrity, availability)
- **Governance** = the policies/oversight that keep AI aligned with legal and business requirements.
- **Compliance** = the narrower job of actually adhering to specific regulations (HIPAA, GDPR, PCI DSS, etc.).
- **Interpretability** = can a human see *how* the model decided? **Explainability** = can a human understand the input→output relationship, even without seeing the internals? Interpretability ⇒ usually lower raw performance.

## The 8 Responsible AI dimensions (memorize close to verbatim)

Fairness · Explainability · Privacy & security · Transparency · Veracity & robustness · Governance · Safety · Controllability.

## Responsible AI services, by lifecycle stage

| Stage | Service |
|---|---|
| Training data | SageMaker Clarify (bias detection), SageMaker Data Wrangler (rebalance data) |
| Inference | Amazon Bedrock Guardrails, Bedrock model evaluation |
| Production | SageMaker Model Monitor (drift), Amazon A2I (human review) |
| Governance | SageMaker Role Manager, Model Cards, Model Dashboard, AWS AI Service Cards |

## GenAI risks — one line each

- **Toxicity** — offensive/inappropriate output; mitigate via curated training data + guardrail filters.
- **Hallucination** — confident but false claims; mitigate via user education, independent verification, RAG/grounding.
- **Poisoning** — malicious data injected at *training* time.
- **Hijacking / prompt injection** — malicious instructions embedded in the *prompt*.
- **Exposure** — model reveals sensitive data it saw during training/context.
- **Prompt leaking** — model reveals its own system prompt/instructions.
- **Jailbreaking** — circumventing built-in safety constraints (e.g. many-shot jailbreaking).

## The Generative AI Security Scoping Matrix — 5 scopes, low to high ownership

1. Consumer App (ChatGPT) → 2. Enterprise App w/ GenAI features (Salesforce Einstein GPT) → 3. Pre-trained Models (Bedrock base models) → 4. Fine-tuned Models (Bedrock custom models, SageMaker JumpStart) → 5. Self-trained Models (SageMaker, from scratch).

## Shared Responsibility Model, for AI

- **AWS:** security *of* the cloud — infrastructure behind Bedrock, SageMaker, etc.
- **You:** security *in* the cloud — data management, access controls, actually configuring Guardrails, encrypting your own data.

## AWS compliance certifications to recognize by name

NIST, ENISA, ISO, AWS SOC reports, HIPAA, GDPR, PCI DSS — AWS holds 140+ total.

## MLOps — the six principles

Version control · Automation · Continuous Integration · Continuous Delivery · Continuous Retraining · Continuous Monitoring.

## Exam gotchas / easy mix-ups

- **Interpretability ≠ Explainability.** Interpretability is seeing the actual mechanism (decision trees); explainability can work on a black box (neural nets) via tools like PDPs.
- **Model Cards ≠ AI Service Cards.** Model Cards document *your own* models (via SageMaker Model Cards); AI Service Cards are AWS's own published documentation for its managed AI services. Same pattern, different owner.
- **Poisoning is a training-time attack; prompt injection/hijacking is an inference-time attack.** Don't confuse the two even though both are "malicious input."
- **Prompt leaking ≠ prompt injection.** Leaking exposes *your* system prompt to the user; injection is the user smuggling instructions *into* the model.
- **Governance vs. Compliance:** Governance is the broader policy/oversight function; Compliance is the specific act of meeting a named regulation.
- **This module's Guardrails content lives in the Bedrock module** (`03. amazon_bedrock_and_genai/05_bedrock_guardrails_agents_and_monitoring.md`) — don't expect a duplicate explanation here; this module covers the *why* and the surrounding governance context instead.
- **Classical ML performance metrics (accuracy/precision/recall/F1)** are explained in full in the AI and Machine Learning module — this module only covers them from the "monitoring AI systems in production" angle.

## Module files

1. `00_responsible_ai_fundamentals.md` — Responsible AI vs. Security vs. Governance/Compliance, the 8 dimensions, AWS Responsible AI services, AI Service Cards, Model Cards
2. `01_interpretability_and_explainability.md` — interpretability vs. explainability, the performance trade-off, Decision Trees, PDPs, Human-Centered Design
3. `02_genai_risks_and_mitigations.md` — toxicity, hallucinations, plagiarism, and the named prompt-attack patterns (poisoning, hijacking, exposure, leaking, jailbreaking)
4. `03_compliance_governance_and_mlops.md` — regulated workloads, AI compliance challenges, AWS's own certifications, building a governance program, data governance, the GenAI Security Scoping Matrix, ML project phases, MLOps
5. `04_security_privacy_and_shared_responsibility.md` — AI-specific security concerns, monitoring AI systems, the Shared Responsibility Model, secure data engineering practices
6. `05_cheatsheet.md` — this file
