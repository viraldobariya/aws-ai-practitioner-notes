# Amazon Q — Overview & AWS Quick

## What "Amazon Q" actually is

Amazon Q is AWS's umbrella name for a family of GenAI-powered assistants, each built on top of Amazon Bedrock but packaged as a finished, opinionated product rather than something you assemble yourself. That's the core distinction worth holding onto throughout this module: **Bedrock is the raw platform** for building your own GenAI applications — you choose the model, wire up your own Knowledge Base, write your own Agent action groups, pick your own guardrail policies. **Amazon Q products are AWS's own managed applications built on top of that same platform**, aimed at a specific job — answering business questions grounded in your company's data, writing code, understanding your AWS account — with the RAG pipeline, orchestration, and UI already built for you. You trade flexibility for speed: a Q product gets you to a working assistant far faster than building the equivalent in Bedrock yourself, but you're also working within whatever that specific Q product was designed to do.

This module covers the current Q product lineup as it actually stands today, which — and this is worth being upfront about — has shifted meaningfully even during this course's own lifetime. The naming in this space moves quickly, so treat every product name here as "current as of when this was written" and double-check AWS's own product pages before relying on an exact name in an exam or in production planning.

## The big rename: Amazon Q Business → AWS Quick

**Amazon Q Business** — the enterprise assistant that answered questions grounded in your company's documents and apps — was folded into a broader product AWS launched in October 2025 under the name **Amazon Quick Suite**, which has since been shortened in AWS's own current documentation to simply **AWS Quick** (also referred to as "Amazon Quick" in some still-circulating course and marketing material — if you see either name, they refer to the same evolving product). The same announcement folded in **Amazon QuickSight** too: QuickSight continues to exist, but now as **Quick Sight**, one feature inside AWS Quick rather than a separate product — and AWS is explicit that existing QuickSight APIs, SDKs, and integrations keep working unchanged, so this was a repackaging and expansion, not a breaking rewrite. Worth knowing for the exam and for production planning alike: AWS's own 2026 service-availability updates list the legacy **Amazon Q Business** service as moving toward end of support, alongside Amazon Kendra — if you're building something new today, build it on AWS Quick directly rather than on the old Q Business product name.

AWS Quick is pitched as an **agentic AI workspace**, not just a chatbot: you interact through natural language chat, and it uses AI agents to act against your connected data and applications — answering questions, researching, producing reports, building dashboards, automating multi-step workflows, and even building small web apps, all from one place. It's explicitly built on Amazon Bedrock, and AWS states your data is never used to train the underlying models, the same privacy guarantee Bedrock itself makes.

### AWS Quick's components

| Component | What it does |
|---|---|
| **Quick Index** | A unified, searchable, fully-managed RAG knowledge base of your company's data — functionally the same idea as a Bedrock Knowledge Base, but managed entirely inside Quick. Pulls from S3, SharePoint, OneDrive, Google Drive, Confluence, web pages, and more |
| **Quick Research** | A deep-research agent that combines your internal data (via Quick Index) with live internet search, and returns a cited report rather than a single short answer |
| **Quick Flows** | Simple automations described in natural language — "every Monday, email the latest sales dashboard to my team" — aimed at ordinary business users, not developers |
| **Quick Automate** | Multi-step agentic workflows across systems, including human approval steps, aimed at power users orchestrating real business processes rather than one-off tasks |
| **Quick Sight** | The business-intelligence layer (formerly standalone Amazon QuickSight) — dashboards, visualizations, and natural-language questions over your structured data, now integrated as part of the same assistant |
| **Apps in Quick** | Build and publish small interactive web apps (a project tracker, a data-entry form, a customer dashboard) by describing them in natural language — describe, generate, preview, iterate, publish, with no coding required |
| **Spaces** | A shared workspace of documents, dashboards, and agents a team works from together |
| **Library / proactive feed / always-on agents** | Cross-surface conveniences: one place to find recently viewed/shared/favorited items, a feed that surfaces what needs attention, and agents that keep working in the background across sessions |

### How it connects to your data and other systems

Two separate integration mechanisms, worth keeping distinct: **Knowledge Bases** (fully-managed RAG, indexing documents and structured data into Quick Index — Amazon S3, Google Drive, OneDrive, SharePoint, Confluence, Web Crawler, plus 30+ structured sources like Redshift, Athena, RDS, and Snowflake feeding Quick Sight specifically) versus **Actions** (letting an agent actually *do* something in a third-party system — create a Jira ticket, update a Salesforce record, post to Slack — through more than 100 pre-built connectors, or through your own custom connectors via **MCP (Model Context Protocol)** and **OpenAPI**). The practical distinction is the same one that separates a Bedrock Knowledge Base from a Bedrock Agent's Action Groups: Knowledge Bases let the assistant *know* things; Actions let it *do* things.

### Authentication and access control

For organizational use, users authenticate through **IAM Identity Center** (which can itself be federated with an external identity provider — Google, Microsoft Active Directory, Okta, and so on). The genuinely important access-control detail: a user only ever receives answers generated from documents **they personally have permission to see** — the assistant inherits and respects your existing document-level permissions rather than exposing everything indexed into Quick Index to every user equally. This is the detail worth remembering above all else for this topic, since "does the chatbot leak documents a user shouldn't see" is exactly the kind of practical/security question that comes up in real deployments, not just on the exam.

Separately, AWS Quick also now offers a lighter-weight, **individual signup path** — aws.com/quick, with email/social login (Google, Apple, Amazon, GitHub), no AWS account required, with Free and Plus plans. This is a meaningfully different access model from the enterprise IAM Identity Center path above, aimed at an individual user rather than an organization-wide rollout — worth distinguishing the two when someone asks "how do I even get access to this."

## Why this matters next to Bedrock

If a use case is "answer questions grounded in our company's SharePoint/Confluence/S3 documents, with proper per-user access control, and I don't want to build or operate the RAG pipeline myself" — AWS Quick is very likely the right starting point, not a hand-rolled Bedrock Knowledge Base + Agent. If instead the use case needs custom model choice, custom chunking/embedding strategy, a bespoke reasoning loop, or integration into your own application's UI rather than a chat surface — that's exactly when you reach for Bedrock directly (see `03. amazon_bedrock_and_genai/`). In practice, these aren't even fully separate choices: AWS Quick is *built on* Bedrock, so understanding Bedrock's RAG and Agent mechanics (covered in that module) directly explains what's happening underneath Quick Index and Quick Automate, even though you never touch that layer yourself when using Quick.

The rest of this module covers **Amazon Q Developer** (the coding/console assistant — a genuinely separate product from AWS Quick, aimed at developers rather than business users) and the smaller, service-embedded "Amazon Q for X" integrations still worth knowing for the exam.
