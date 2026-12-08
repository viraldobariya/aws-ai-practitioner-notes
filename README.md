# AWS Certified AI Practitioner (AIF-C01) — Notes

Personal study notes for the AWS Certified AI Practitioner exam, built from the course material (slides + syllabus), fact-checked and expanded with independent research, and extended with production-practical content that goes beyond what the exam actually tests.

**These notes are not capped at exam scope.** I'm using this certification as a foundation while interning, with the expectation of working on real GenAI/AWS projects afterward — so wherever something matters in a real deployment (metadata-based access control, auth/credential delivery patterns, RAG failure modes, pricing tradeoffs) it's covered here in depth, even if AIF-C01 only asks about it at a surface level. The course/syllabus is treated as a *floor* (nothing exam-relevant should be missing), not a ceiling.

## How this is organized

Each numbered folder is one course module. Inside a module, files are numbered `00_`, `01_`, … in the order they're meant to be read, and each module ends with a `_cheatsheet.md` (or `_pricing_and_cheatsheet.md`) file — a dense, one-page recap meant for last-minute review rather than first-time learning.

| # | Module | Covers |
|---|---|---|
| 1 | [`introduction_to_ai`](01.%20introduction_to_ai/) | What AI actually is, how it works, where it sits relative to ML/DL |
| 2 | [`introduction_to_aws_and_cloud`](02.%20introduction_to_aws_and_cloud/) | Cloud computing fundamentals, AWS global infrastructure, account basics |
| 3 | [`amazon_bedrock_and_genai`](03.%20amazon_bedrock_and_genai/) | GenAI concepts, Bedrock models/pricing/inference profiles, fine-tuning, RAG & Knowledge Bases, Guardrails & Agents, evaluation, Titan/Nova, auth & access, hands-on notes |
| 4 | [`prompt_engineering`](04.%20prompt_engineering/) | Prompting fundamentals, techniques and templates |
| 5 | [`amazon_q`](05.%20amazon_q/) | Amazon Q product family, the AWS Quick rebrand, Amazon Q Developer |
| 6 | [`ai_and_machine_learning`](06.%20ai_and_machine_learning/) | ML/DL/GenAI hierarchy, supervised/unsupervised/self-supervised learning, RL & RLHF, model fit & evaluation metrics, the ML project lifecycle |
| 7 | [`aws_managed_ai_services`](07.%20aws_managed_ai_services/) | Comprehend, Transcribe, Polly, Rekognition, Textract, Kendra, Lex, Personalize, healthcare AI services, ML hardware |
| 8 | [`amazon_sagemaker`](08.%20amazon_sagemaker/) | SageMaker AI positioning, Studio & data prep, training & tuning, deployment & inference, MLOps & governance, Clarify & Ground Truth |
| 9 | [`responsible_ai_security_compliance_governance`](09.%20responsible_ai_security_compliance_governance/) | Responsible AI fundamentals, interpretability, GenAI risk mitigation, compliance/governance, shared responsibility |
| 10 | [`aws_security_services_and_more`](10.%20aws_security_services_and_more/) | IAM/S3/EC2/Lambda recap, VPC networking for AI workloads, security/governance/audit services, services supporting Bedrock & SageMaker |

Most files also carry a "Module Index" / "Related files" footer so you can navigate without coming back here.

## A note on currency

AWS's AI/ML product lineup moves fast enough that some of what the course teaches has already changed by the time these notes were written. Known shifts already flagged inline, in case you're skimming instead of reading end to end:

- **Amazon Mechanical Turk** shut down permanently (September 30, 2026).
- **Amazon Q Developer's IDE plugins** are being sunset (April 30, 2027); **Kiro** is the successor.
- **Amazon Q Business + Amazon QuickSight** were folded into **AWS Quick** (formerly "Amazon Quick Suite").
- **Amazon Kendra** moved to maintenance mode (June 30, 2026) and is closed to new customers; AWS recommends a **Bedrock Managed Knowledge Base** instead.
- **Amazon Bedrock Agents** was renamed **Agents Classic** and is also in maintenance mode; **Bedrock AgentCore** is the recommended successor platform.
- **Amazon SageMaker** was renamed **SageMaker AI**, with **SageMaker Unified Studio** as a separate, broader product.

Treat any specific product name, price, or feature-availability claim in here as "current as of when it was written," and double-check AWS's own docs before relying on it for a real decision — this repo is a study/reference aid, not a substitute for AWS's official documentation.

## Disclaimer

These are personal notes, not official AWS material. Content has been fact-checked against AWS documentation where feasible, but AWS service details change quickly — verify anything load-bearing (pricing, limits, current product names) against the live AWS docs before acting on it.
