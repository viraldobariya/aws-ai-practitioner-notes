# AWS Security Services & More — Cheat Sheet

The course's own framing for this entire module: these are high-level recaps from other AWS courses — exam questions on them stay at the **service-definition** level, not deep implementation detail. This cheat sheet mirrors that: short, recognition-level recall, not a replacement for the full-depth SAA notes these services already have.

## One-line definitions (the course's own "Section Summary" slides, condensed)

- **IAM Users** — mapped to a physical person, has console login credentials.
- **IAM Groups** — contain users only, never other groups.
- **IAM Policies** — JSON documents defining permissions for users or groups.
- **IAM Roles** — for EC2 instances or AWS services to act on your behalf.
- **EC2 Instance** — AMI (OS) + instance size (CPU/RAM) + storage + security groups + user data.
- **AWS Lambda** — serverless Function-as-a-Service, scales automatically.
- **VPC Endpoint (via PrivateLink)** — private access to an AWS service from inside your VPC.
- **S3 Gateway Endpoint** — private access to Amazon S3 specifically, no PrivateLink involved.
- **Amazon Macie** — finds sensitive data (PII) in S3 buckets.
- **AWS Config** — tracks configuration changes and evaluates compliance against rules.
- **Amazon Inspector** — finds software vulnerabilities in EC2, ECR images, and Lambda.
- **AWS CloudTrail** — tracks every API call made by users within the account.
- **AWS Artifact** — on-demand access to AWS's compliance reports (PCI, ISO, SOC) and agreements (BAA). "Not really a service" — just a documentation portal.
- **AWS Audit Manager** — continuously gathers evidence and assesses risk/compliance against prebuilt or custom frameworks (CIS, GDPR, HIPAA, PCI DSS, SOC 2).
- **AWS Trusted Advisor** — account-wide recommendations across 6 categories (cost, performance, security, fault tolerance, service limits, operational excellence); full checks need Business/Enterprise Support.

## VPC essentials for this exam, specifically

Only 4 things matter at this level: **VPC & Subnets**, **Internet Gateway & NAT Gateway**, **VPC Endpoints & PrivateLink** — and the scenario they always map to: **deploying models privately / reaching AWS services without the public internet.**

## The Bedrock/SageMaker security pattern, in one shape

**IAM** (who can act) + **PrivateLink/VPC Endpoints** (keep traffic private) + **CloudTrail/Config** (log and track) + **Guardrails/KMS** (control and protect the content/data). Almost every "secure this Bedrock/SageMaker scenario" question is asking which one of these four the question is pointing at.

## Exam gotchas / easy mix-ups

- **Artifact ≠ Audit Manager.** Artifact is a static documentation portal (download AWS's own compliance reports). Audit Manager is an active, continuous evidence-gathering service for *your own* workloads.
- **Gateway endpoint ≠ Interface endpoint.** Gateway endpoints (S3, DynamoDB only) are free route-table entries. Interface endpoints (everything else, including Bedrock) are PrivateLink-powered ENIs with an hourly + per-GB cost.
- **Trusted Advisor's full check set is gated behind Business/Enterprise Support** — don't assume the free tier gives you everything.
- **Bedrock + SSE-KMS encrypted S3 needs TWO grants on the IAM role** — S3 access AND `kms:Decrypt` on the specific key. Missing either one breaks it, and it's a very common real misconfiguration.
- **Config doesn't block anything** — it reports non-compliance; it doesn't prevent the action. SCPs/IAM policies are what actually enforce/block.
- **CloudTrail's `additionalEventData.inferenceRegion`** tells you where a cross-region Bedrock call actually ran, separate from the source region the event is logged under.

## Module files

1. `00_iam_s3_ec2_lambda_recap.md` — condensed IAM/S3/EC2/Lambda definitions, pointing to full-depth SAA notes
2. `01_vpc_networking_for_ai_workloads.md` — VPC/Subnets/IGW/NAT recap + VPC Endpoints & PrivateLink for private model access
3. `02_security_governance_and_audit_services.md` — Macie/Config/Inspector/CloudTrail recap + full depth on Artifact, Audit Manager, Trusted Advisor
4. `03_aws_services_for_bedrock_and_sagemaker.md` — IAM/Guardrails/CloudTrail/Config/PrivateLink applied specifically to Bedrock and SageMaker, plus the SSE-KMS and VPC-deployment architectures
5. `04_cheatsheet.md` — this file
