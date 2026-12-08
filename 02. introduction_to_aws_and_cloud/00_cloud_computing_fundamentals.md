# Cloud Computing Fundamentals

This exam is explicitly **not** a deep dive on the AWS Cloud itself — it assumes you already have basic IT literacy and spends its real depth on AI services. This file and the next are a fast, clean recap of the cloud concepts the exam still expects you to know cold, not a re-teaching of AWS fundamentals from scratch (that depth already lives in the AWS-SAA-Notes project, cross-referenced below where useful).

## The traditional IT problem cloud computing solves

A server, at its core, is just compute (CPU), memory (RAM), storage, a database for structured data, and networking (routers, switches, DNS) — bundled into one box, or one data center full of boxes. Traditionally, running your own infrastructure meant literally owning or renting that data center, which comes with a specific, recurring set of problems: you pay rent on the physical space, you pay for power and cooling, adding or replacing hardware takes real time, scaling is physically limited by what you've already bought, you need a 24/7 team to monitor it, and you're on the hook for disaster planning (earthquakes, power outages, fire) yourself.

**Cloud computing** is the answer: on-demand delivery of compute, storage, databases, and other IT resources through a cloud platform, priced pay-as-you-go. You provision exactly the resource type and size you need, get it almost instantly, and AWS owns and maintains the actual physical hardware — you just provision and use what you need through a web console or API. Gmail, Dropbox, and Netflix are all everyday examples of the same underlying idea: you consume a service without ever owning or managing the infrastructure behind it (Dropbox and Netflix, notably, are themselves built on top of AWS).

## The five characteristics of cloud computing

A standard definition worth having memorized, since it shows up almost verbatim on the exam:

- **On-demand self-service** — you provision resources yourself, with no human interaction required from the provider.
- **Broad network access** — resources are available over the network and reachable from diverse client platforms (laptop, phone, API).
- **Multi-tenancy and resource pooling** — many customers share the same underlying physical infrastructure, securely and privately isolated from each other.
- **Rapid elasticity and scalability** — resources can be acquired and released automatically and quickly, scaling with actual demand.
- **Measured service** — usage is metered, and you pay precisely for what you used.

## The six advantages of cloud computing

- **Trade CAPEX for OPEX** — you stop buying hardware outright (capital expense) and instead pay for usage (operational expense), lowering total cost of ownership.
- **Benefit from massive economies of scale** — AWS's own scale lets it push prices down in a way no single company's own data center could match.
- **Stop guessing capacity** — scale to actual measured usage instead of over-provisioning "just in case."
- **Increase speed and agility** — new resources are available in minutes, not the weeks or months procurement used to take.
- **Stop spending money running and maintaining data centers** — that specialized, non-differentiating labor goes away entirely.
- **Go global in minutes** — deploy into any AWS Region worldwide, leveraging infrastructure that already exists there.

Restated slightly differently (the same ideas, in the vocabulary the exam also uses): cloud computing solves **flexibility** (change resource types as needed), **cost-effectiveness** (pay only for what's used), **scalability** (handle larger load by strengthening or adding nodes), **elasticity** (scale out and back in as demand rises and falls), **high availability and fault tolerance** (built across multiple data centers), and **agility** (develop, test, and ship faster).

## Cloud deployment models

- **Public cloud** — resources owned and operated by a third-party provider (AWS, Azure, GCP), delivered over the internet. Gets you all six advantages above.
- **Private cloud** — cloud-style services used by a single organization only, not exposed publicly — full control, often chosen for strict security or compliance needs on especially sensitive workloads.
- **Hybrid cloud** — some infrastructure stays on-premises (for sensitive data or legacy systems you can't easily move), while other capabilities extend into the public cloud — a deliberate trade-off balancing control over sensitive assets against the public cloud's flexibility and cost-effectiveness.

## Types of cloud computing (the service models)

The classic **IaaS / PaaS / SaaS** ladder, and what's actually "managed by you" vs. "managed by the provider" shifts at each level:

| Layer | IaaS | PaaS | SaaS |
|---|---|---|---|
| What you manage | OS, runtime, middleware, your app and data | Your app and data only | Nothing — it's a finished product |
| What the provider manages | Virtualization, servers, storage, networking | + OS, runtime, middleware | Everything |
| AWS example | Amazon EC2 | Elastic Beanstalk | Many AWS AI services (e.g. Rekognition) |
| Other examples | GCP, Azure, DigitalOcean, Linode | Heroku, Google App Engine, Windows Azure | Gmail, Dropbox, Zoom |

**IaaS** gives you the raw building blocks — networking, compute, storage — with the highest flexibility and the closest parallel to running your own on-premises servers, just rented instead of owned. **PaaS** removes infrastructure management entirely, so you focus purely on deploying and running your own application code. **SaaS** is a complete, ready-to-use product you consume as-is — and it's worth specifically noting that most of the managed AI services covered in `07. aws_managed_ai_services/` (Rekognition, Comprehend, Transcribe, and the rest) are themselves SaaS from the customer's point of view: you call an API and get a result, with zero infrastructure of your own to run or scale.

## Cloud pricing fundamentals

AWS pricing, at the most basic level, breaks into three components, all pay-as-you-go: **compute** (pay for the time compute resources actually run), **storage** (pay for data actually stored), and **data transfer OUT of the cloud** (data transfer **in** is free — the asymmetry is deliberate, and worth remembering, since it comes up constantly across every AWS service's pricing page, not just AI services). This basic shape is exactly what makes the cloud's economics fundamentally different from the traditional IT problem above: no upfront infrastructure spend, only ongoing, metered usage.
