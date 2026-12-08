# AWS Global Infrastructure & Account Basics

## AWS, briefly, in numbers and history

AWS launched internally in 2002, went public in 2004 with SQS, and relaunched more broadly in 2006 with SQS, S3, and EC2 together — the three services that really defined "AWS" as a platform. It expanded into Europe by 2007. As of the course's own figures, AWS runs at roughly $90 billion in annual revenue, holds around 31% of the cloud infrastructure market (ahead of Microsoft Azure's ~25%), has been the Gartner Magic Quadrant's leader for over a decade running, and serves well over a million active customers. Use cases span enterprise IT, backup and storage, big data analytics, website hosting, mobile and social apps, and gaming — essentially any workload, not something narrow.

## AWS Global Infrastructure — the four layers

- **Regions** — a Region is a cluster of data centers in one geographic area, named like `us-east-1` or `eu-west-3`. Most AWS services are **Region-scoped**: a resource you create in one Region doesn't exist in any other, and data never leaves a Region without your explicit action.
- **Availability Zones (AZs)** — each Region has multiple AZs (minimum 3, often more, max 6 depending on the Region), named like `ap-southeast-2a`. Each AZ is one or more discrete data centers with its own redundant power, networking, and connectivity, physically isolated from the others so a disaster in one AZ doesn't take down the whole Region — while still being connected to the other AZs in the same Region by high-bandwidth, ultra-low-latency links.
- **Data centers** — the actual physical buildings inside an AZ.
- **Edge Locations / Points of Presence (PoPs)** — AWS has 400+ edge locations (plus 10+ regional caches) across 90+ cities in 40+ countries, used to deliver content (CloudFront) and run certain compute/DNS functions much closer to end users than a Region would allow, cutting latency.

### Choosing a Region, in practice

Four factors genuinely drive this decision, and they're worth holding as a checklist rather than just memorizing: **compliance** (data governance or legal requirements that mean data must never leave a specific geography without explicit permission), **latency** (proximity to your actual customers), **service availability** (new AWS services and features roll out to Regions gradually, not everywhere at once — check the Region table before assuming a service is available where you want it), and **pricing** (prices vary Region to Region and are fully transparent on each service's own pricing page).

### Global vs. Region-scoped services

A small but genuinely exam-relevant distinction: a handful of AWS services are **global** — Identity and Access Management (IAM), Route 53 (DNS), CloudFront (CDN), and WAF (Web Application Firewall) — while the overwhelming majority of services, including essentially every AI service covered in this notes project, are **Region-scoped**: EC2, Elastic Beanstalk, Lambda, Rekognition, Bedrock, SageMaker, and so on all need to be used (and often provisioned/configured) per-Region.

## IAM, security, and the shared responsibility model — the essentials

This exam needs IAM fluency primarily as it applies to *calling AI services securely* (covered in depth in `03. amazon_bedrock_and_genai/09_bedrock_authentication_and_access.md`), not a from-scratch IAM deep dive — if you want that depth, the AWS-SAA-Notes project already has it (`dva_04_iam_and_cli/` and `17. iam_advanced/`). The one concept worth restating cleanly here because it genuinely recurs across the whole AI Practitioner syllabus (data privacy, model security, compliance) is the **Shared Responsibility Model**: AWS is responsible for the **security of the cloud** — the physical data centers, hardware, networking, and the managed services' own underlying infrastructure — while you, the customer, are responsible for the **security in the cloud** — your data, your IAM configuration, your access policies, and (for AI workloads specifically) things like which Guardrails you configure, whether you've locked down who can invoke which model, and how you've classified and protected the data you feed into a Knowledge Base or a fine-tuning job. The split shifts depending on the service: for a fully managed, serverless AI service like Bedrock or Rekognition, AWS manages far more of the stack than it would for a self-managed EC2-hosted ML workload — but "your data and your access control" always stays on your side of the line.

One more AWS-wide policy worth a single mention: the **AWS Acceptable Use Policy** prohibits illegal/harmful/offensive use, security violations, network abuse, and email/messaging abuse — this is the baseline legal floor every AWS customer agrees to, and it's part of why Bedrock's own Guardrails and content-filtering features exist as a *technical* complement to this *policy*-level requirement.

## Cost awareness

Worth saying plainly since it applies to this whole notes project: using AWS's AI services is not free. Some offer free tiers or trials (Amazon Q, for instance), but the sensible default working habit is the same one from the Bedrock module — tear down or turn off anything you spin up for a lab or a test the moment you're done with it, and keep an eye on what you've left running.
