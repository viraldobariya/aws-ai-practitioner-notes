# Security, Governance & Audit Services

AWS groups six services under "Tools for Governance": Config, Inspector, Audit Manager, Artifact, CloudTrail, and Trusted Advisor. Four of these (Macie, Config, Inspector, CloudTrail) already have full, verified depth from earlier AWS study — this file keeps those to a service-definition recap and spends its real depth on the three that are genuinely new: Artifact, Audit Manager, and Trusted Advisor.

## The four familiar ones, recapped

- **Amazon Macie** — finds sensitive data (PII, credentials, financial data) sitting in Amazon S3 buckets, using machine learning plus pattern matching, and raises findings you can route through EventBridge to Lambda or SNS for automated response. For an AI pipeline specifically, this is the tool for answering "did a training dataset we pulled into S3 accidentally contain PII we never meant to train on."
- **AWS Config** — tracks configuration changes across your resources and evaluates them against compliance rules (managed or custom), without blocking anything itself — it tells you what's wrong, it doesn't prevent it. For AI workloads: tracking configuration drift on a Bedrock Guardrail, a SageMaker endpoint, or an S3 bucket holding training data.
- **Amazon Inspector** — automated vulnerability scanning for EC2 (via the SSM Agent), Lambda functions, and container images in ECR, scored against CVE databases. Relevant to AI workloads wherever your own inference or training code runs inside Lambda or containers.
- **AWS CloudTrail** — the audit log of every API call made in your account, from the console, CLI, SDK, or another AWS service acting on your behalf. This is the mechanism behind "who called this Bedrock model, and when" (see `05_bedrock_guardrails_agents_and_monitoring.md`'s CloudWatch section for the Bedrock-specific logging angle, and `03_aws_services_for_bedrock_and_sagemaker.md` in this module for CloudTrail applied specifically to Bedrock API calls).

Full depth on all four: `/home/viral/mydata/devops/aws developer associate/AWS-SAA-Notes/18. security_and_encryption/macie.md` and `inspector.md`, and `16. monitoring_and_audit/config.md` and `cloudtrail.md`.

## AWS Artifact — "not really a service"

The course's own framing is worth keeping: Artifact isn't a service you configure or that does anything active — it's a **portal** giving you on-demand access to AWS's own compliance documentation and agreements.

- **Artifact Reports** — download AWS's own security and compliance documents produced by third-party auditors: ISO certifications, PCI (Payment Card Industry) reports, and SOC (System and Organization Control) reports.
- **Artifact Agreements** — review, accept, and track AWS agreements such as the Business Associate Addendum (BAA, the HIPAA-related agreement) for an individual account or across your whole organization.
- **Artifact for third-party reports** — on-demand access to the compliance reports of Independent Software Vendors (ISVs) listed on AWS Marketplace, available specifically to customers who've been granted access to Marketplace Vendor Insights for that ISV, with the option to get notified automatically when a new report is published.

The practical use case: supporting internal audit or compliance work without having to individually request documentation from AWS support every time an auditor asks "prove you're PCI/ISO/SOC compliant at the infrastructure layer."

## AWS Audit Manager

Audit Manager continuously assesses the risk and compliance of your AWS workloads — it automates the otherwise manual, exhausting work of gathering audit evidence, rather than replacing human judgment about whether you're actually compliant.

It ships with **prebuilt frameworks** covering the standards you'll actually be asked about: the CIS AWS Foundations Benchmark (1.2.0 and 1.3.0), GDPR, HIPAA, PCI DSS v3.2.1, and SOC 2 — or you can define a fully custom framework for an internal or less common standard.

The workflow, matching the course's own diagram:

```
Select Framework → Define the Scope → Automated Evidence Collection → Identify Root Causes → Generate Reports
  (prebuilt or        (which accounts/      (continuously gathers        (filter/group data    (audit-ready reports
   custom)             services, which       evidence once the            to dig into causes      with direct links
                       region, in scope)      assessment is active)        of non-compliance)       to the evidence)
```

Audit Manager also supports **control reviews** — either conducted directly, or delegated out to the actual resource owners who can best validate a given control — which matters for a large org where the central compliance team doesn't necessarily have the technical context to validate every control themselves.

**Why this matters for an AI/ML pipeline specifically:** an ML pipeline typically spans a lot of moving, auditable surface area — training data in S3, custom models, Bedrock Guardrails configuration, fine-tuning jobs, SageMaker endpoints — and manually assembling evidence that each of these pieces complies with, say, HIPAA or PCI DSS for every audit cycle doesn't scale. Audit Manager turns that into a continuously running assessment instead of a quarterly fire drill.

## AWS Trusted Advisor

Trusted Advisor runs a high-level assessment of your entire AWS account with nothing to install, giving recommendations across six categories: **cost optimization, performance, security, fault tolerance, service limits, and operational excellence**.

The real catch, worth knowing cold for the exam: the **full set of checks requires a Business or Enterprise Support plan** — the free tier of Trusted Advisor only surfaces a limited subset of checks. The Business/Enterprise tier also unlocks **programmatic access via the AWS Support API**, letting you pull Trusted Advisor findings into your own automation rather than only checking the console manually.

For an AI workload specifically, Trusted Advisor is a reasonable first, cheap sanity check before reaching for more specialized tools — it'll flag obvious issues like public S3 buckets holding training data, or security groups with overly broad access, well before Audit Manager's formal framework-based assessment comes into play.
