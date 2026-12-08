# Security, Privacy & the Shared Responsibility Model

## Security and privacy concerns specific to AI systems

Three distinct categories of security work an AI system needs, beyond generic application security:

- **Threat detection** — watching for genuinely AI-specific attacks: generated fake content, manipulated data, automated attacks run at machine speed rather than human speed. The practical answer is deploying AI-based threat detection itself, analyzing network traffic, user behavior, and other relevant signals — fighting automated attacks with automated detection, since human-speed review alone can't keep up.
- **Vulnerability management** — identifying weaknesses in the AI system itself: ordinary software bugs, but also *model* weaknesses (susceptibility to adversarial inputs, jailbreaks, prompt injection). This still runs through the familiar security toolkit — security assessments, penetration testing, code review, and disciplined patch management — just pointed at a new kind of asset.
- **Infrastructure protection** — securing the cloud platform, edge devices, and data stores the AI system actually runs on: access control, network segmentation, encryption, and genuine resilience against systems failures, not just attacks.

Two specific risks worth calling out on their own, since they come up constantly:

- **Prompt injection** — manipulated input prompts crafted to produce malicious or undesirable output. The mitigation is guardrails: prompt filtering, sanitization, and validation before a prompt ever reaches the model (see `02_genai_risks_and_mitigations.md` in this module, and Bedrock's Guardrails in `05_bedrock_guardrails_agents_and_monitoring.md`).
- **Data encryption** — encrypting data both at rest and in transit, and managing encryption keys properly so they're protected against unauthorized access. This is completely standard AWS encryption practice (KMS, TLS) applied to AI workloads specifically — nothing AI-unique about the mechanism, just a reminder that AI pipelines move a lot of sensitive data (training sets, prompts, generated outputs) that needs the same discipline as any other sensitive data.

## Monitoring AI systems in production

Two different kinds of monitoring, worth keeping distinct:

**Performance metrics** — model accuracy (the ratio of correct predictions), precision (of positive predictions, the ratio that were actually correct), recall (of actual positives, the ratio correctly identified), F1-score (a balanced average of precision and recall), and latency (time taken to produce a prediction). These are exactly the classical-ML classification metrics covered in full, with worked examples, in this project's AI and Machine Learning module — this file isn't duplicating that explanation, just flagging that "monitoring AI systems" on the exam is pointing at the same metrics from a production-operations angle rather than a training-time evaluation angle.

**Infrastructure monitoring** — catching bottlenecks and failures at the systems level: compute resource usage (CPU and GPU), network performance, storage, and system logs. This is standard infrastructure observability (the same discipline covered for EC2/ECS/Lambda in the AWS Developer Associate material), just aimed at the servers and services actually running your models.

Both of these ultimately feed back into **bias and fairness, compliance, and Responsible AI** monitoring — a model that's technically fast and accurate can still be silently drifting toward unfair or non-compliant behavior, which is exactly why SageMaker Model Monitor (see `00_responsible_ai_fundamentals.md`) exists as a distinct, ongoing production concern rather than a one-time pre-launch check.

## The AWS Shared Responsibility Model, applied to AI

The same shared-responsibility split that governs every AWS service applies directly to AI workloads:

- **AWS's responsibility — security *of* the cloud:** protecting the physical infrastructure (hardware, software, facilities, networking) that every AWS service runs on top of, including managed AI services like Bedrock and SageMaker themselves.
- **Your responsibility — security *in* the cloud:** for Bedrock specifically, you're responsible for data management, access controls, actually setting up and configuring Guardrails, and encrypting your own application data. AWS gives you the mechanism; you have to actually turn it on and configure it correctly.
- **Shared controls:** patch management, configuration management, and awareness/training are joint responsibilities, split along lines specific to each service.

The practical exam (and real-world) framing worth internalizing: AWS will never misconfigure *your* Guardrails, leave *your* S3 bucket public, or forget to encrypt *your* training data for you — those are squarely your side of the line, no matter how "managed" the underlying service is.

## Secure data engineering — best practices

**Assessing data quality** — completeness (a diverse, comprehensive range of real scenarios represented), accuracy (up-to-date and genuinely representative), timeliness (how old the data actually is relative to when it's being used), and consistency (coherence maintained across the whole data lifecycle) — supported by ongoing data profiling/monitoring and clear data lineage (see the previous file for what lineage actually means in practice).

**Privacy-enhancing technologies (PETs)** — data masking and obfuscation to reduce the blast radius of a potential data breach, and encryption/tokenization to protect data while it's actually being processed and used, not just while it's sitting at rest.

**Data access control** — a real data governance framework with clear policies, role-based access control and fine-grained permissions (least privilege, not broad default access), single sign-on and MFA for anyone touching the data, logging and monitoring of every access event, and a regular cadence of reviewing and tightening access rights rather than letting permissions accumulate indefinitely.

**Data integrity** — making sure data stays complete, consistent, and free of errors; a real backup-and-recovery strategy; maintained data lineage and audit trails; and active monitoring/testing of the integrity controls themselves, rather than assuming a control that was correct at setup time is still correct months later.

The thread connecting all four of these: none of them are AI-specific controls in isolation — they're standard data-engineering and security discipline — but an AI pipeline tends to touch *more* sensitive data, in *more* places (training sets, embeddings, prompts, generated outputs, fine-tuning datasets), than a typical application does, which is exactly why they're worth calling out explicitly for AI workloads rather than assuming "we already do security" covers it.
