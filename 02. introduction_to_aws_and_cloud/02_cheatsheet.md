# Introduction to AWS & Cloud — Quick Recap

Another short, foundational module — real AWS depth (IAM, networking, every other service) already lives in the AWS-SAA-Notes project; this is just the "don't get blindsided" layer for the AI Practitioner exam.

## The five characteristics (memorize cold)

On-demand self-service, broad network access, multi-tenancy/resource pooling, rapid elasticity/scalability, measured service.

## The six advantages

CAPEX→OPEX, economies of scale, stop guessing capacity, increased speed/agility, no more data-center maintenance, go global in minutes.

## IaaS vs. PaaS vs. SaaS

| | You manage | AWS example |
|---|---|---|
| IaaS | OS up | EC2 |
| PaaS | App + data only | Elastic Beanstalk |
| SaaS | Nothing | Rekognition (and most AI services) |

## AWS pricing — 3 fundamentals

Compute (pay for time), Storage (pay for data stored), Data transfer **out** (transfer **in** is free).

## Global infrastructure, in order

Region (data center cluster, most services live here) → Availability Zone (min 3 per Region, isolated but low-latency-linked) → Data center → Edge Location/PoP (400+, for CloudFront-style low-latency delivery).

**Choosing a Region:** compliance, latency, service availability, pricing.

**Global services (the exception to "Region-scoped"):** IAM, Route 53, CloudFront, WAF. Everything else — including every AI service in this project — is Region-scoped.

## Shared Responsibility Model, one line

AWS secures the cloud (hardware, data centers, the managed service's own infra). You secure what's in the cloud (your data, your IAM config, your Guardrails, your access policies).

## Related files in this module

1. `00_cloud_computing_fundamentals.md` — cloud computing basics, 5 characteristics, 6 advantages, deployment models, IaaS/PaaS/SaaS, pricing fundamentals
2. `01_aws_global_infrastructure_and_account_basics.md` — AWS history/facts, Regions/AZs/Edge Locations, choosing a Region, global vs. Region-scoped services, Shared Responsibility Model
3. `02_cheatsheet.md` — this file

Deeper IAM/security notes: `/home/viral/mydata/devops/aws developer associate/AWS-SAA-Notes/dva_04_iam_and_cli/` and `17. iam_advanced/`.
Bedrock-specific auth/IAM (access keys, roles, SigV4, credential delivery): `03. amazon_bedrock_and_genai/09_bedrock_authentication_and_access.md`.
