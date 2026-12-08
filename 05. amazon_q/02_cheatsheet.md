# Amazon Q — Exam Cheat Sheet

## The one-line mental model

**Bedrock = the platform** (you build your own GenAI app on it). **Amazon Q products = AWS's own finished GenAI apps**, built on that same platform, aimed at a specific job.

## The product family, at a glance

| Product | Job | Who it's for |
|---|---|---|
| **AWS Quick** (formerly Amazon Quick Suite; absorbed Amazon Q Business and Amazon QuickSight) | Agentic workspace: research, RAG chat over company data, dashboards, automation, app building | Business users and knowledge workers |
| **Amazon Q Developer** | Coding assistant + AWS account/console assistant | Developers and anyone operating AWS resources |
| **Amazon Q for EC2 / Glue / Chatbot / QuickSight (legacy names)** | Task-specific embedded help inside a given AWS service | Users of that specific service |
| **PartyRock** | No-code GenAI app-building playground, built on Bedrock, no AWS account needed | Learners/experimenters — distinct from "Apps in Quick," which is the enterprise/production equivalent |

## Exam gotchas / things that are easy to mix up

- **Amazon Q Business is a legacy name.** It evolved into **AWS Quick** (October 2025 launch, under the interim name "Amazon Quick Suite"). Amazon QuickSight evolved into **Quick Sight**, now one component inside AWS Quick rather than a standalone product — though its own APIs/SDKs keep working unchanged. AWS's 2026 service-availability updates list the old Amazon Q Business service moving toward end of support — build new work on AWS Quick, not the legacy name.
- **AWS Quick components, by name:** Quick Index (managed RAG knowledge base) → Quick Research (cited, web + internal research) → Quick Flows (simple natural-language automations) → Quick Automate (multi-step agentic workflows with approvals) → Quick Sight (BI/dashboards) → Apps in Quick (no-code web apps). Mixing these up is the single easiest Q-related slip to make.
- **Per-user permission inheritance is the security detail that actually matters.** AWS Quick only ever answers from documents a given authenticated user already has access to — it doesn't flatten everyone's permissions into one shared index.
- **Knowledge Bases vs. Actions, inside AWS Quick:** Knowledge Bases let the assistant *know* things (RAG, read-only). Actions (100+ connectors, or custom via MCP/OpenAPI) let it *do* things in a third-party system. Same conceptual split as Bedrock's Knowledge Bases vs. Agent Action Groups.
- **Amazon Q Developer's IDE plugins are being sunset** — end of support April 30, 2027, new signups closed May 2026, successor is **Kiro**. The console/chat/Chatbot-integration side of Q Developer is a separate part of the product and isn't part of this wind-down.
- **Amazon Q Developer isn't only a coding tool** — it also answers AWS documentation questions, inspects actual resources in your account, suggests CLI commands, and helps with cost/billing analysis and troubleshooting, independent of any IDE.
- **PartyRock ≠ Apps in Quick.** PartyRock is a free, no-AWS-account-required public playground for experimenting with Bedrock-backed GenAI mini-apps. "Apps in Quick" is the equivalent capability built for real organizational use, behind IAM Identity Center, as part of AWS Quick.
- This whole space renames and reorganizes faster than almost anything else on the exam syllabus — if a question's product name feels unfamiliar, it's worth considering that it may be the *older* name for something that's since been folded into AWS Quick, rather than an unfamiliar new product.

## Related files in this module

1. `00_amazon_q_overview_and_aws_quick.md` — what Amazon Q is as a family, the Q Business/QuickSight → AWS Quick evolution, components, integrations, auth
2. `01_amazon_q_developer.md` — coding assistant, agentic features, console/CLI assistant, IDE integrations, the Kiro transition
3. `02_cheatsheet.md` — this file
