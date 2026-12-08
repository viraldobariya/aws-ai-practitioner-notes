# AWS Services Applied to Bedrock & SageMaker

This file is the synthesis point of the whole module: taking the generic AWS services covered above (IAM, VPC/PrivateLink, CloudTrail, Config) and showing exactly how they attach to Bedrock and SageMaker specifically — which is the actual shape the exam tests this material in.

## IAM with Bedrock

Implementing identity verification and resource-level access control for Bedrock means defining roles and permissions scoped to exactly who needs to access which Bedrock resources — a data scientist role might get broad model-invocation access for experimentation, while a production application's role gets narrowly scoped to one specific model or inference profile ARN and nothing else. Full mechanics — access keys, service-specific Bedrock API keys, SigV4, STS, and how roles actually deliver credentials to EC2/Lambda/ECS/EKS/CI/on-prem — are covered in depth in `03. amazon_bedrock_and_genai/09_bedrock_authentication_and_access.md`; this is the one topic in this module that already has its own dedicated file elsewhere, so it isn't repeated here.

## Guardrails for Bedrock

Restricting specific topics in a GenAI application, filtering harmful content, and ensuring compliance with safety policies by analyzing both user inputs and model outputs. Full depth — all six guardrail policies, tiers, versions, and the `ApplyGuardrail` API — lives in `03. amazon_bedrock_and_genai/05_bedrock_guardrails_agents_and_monitoring.md`.

## CloudTrail with Bedrock

CloudTrail logs every API call made to Amazon Bedrock, which is exactly what lets you answer "who called this model, from where, and when." Concretely, this is how you'd investigate an incident: a specific IAM principal is granted permission to access Bedrock, that principal makes `InvokeModel`/`Converse` calls, and CloudTrail logs the full detail of each one — enough to reconstruct exactly what happened after the fact. Cross-region inference adds one more detail worth remembering here too: the `additionalEventData.inferenceRegion` field on a CloudTrail event tells you which region the request was actually processed in, separate from the source region it was logged in (see `03. amazon_bedrock_and_genai/02_bedrock_throughput_pricing_and_inference_profiles.md`).

## Config with Bedrock

AWS Config tracks configuration changes within Bedrock the same way it tracks any other resource — a Guardrail definition changing, a Knowledge Base's data source settings changing, a model customization job's configuration changing — giving you a change history and compliance evaluation on top of it, without you having to build that tracking yourself.

## PrivateLink with Bedrock

Keeping every API call to Bedrock entirely within your private VPC, never touching the public internet — this is the same VPC Endpoint / PrivateLink mechanism covered generically in `01_vpc_networking_for_ai_workloads.md`, applied specifically to Bedrock:

```
VPC
 └─ Private Subnet
     └─ Application → [Bedrock VPC Endpoint, PrivateLink, governed by a
                        Security Group + Endpoint Policy] → Amazon Bedrock Model
```

## Bedrock accessing an encrypted S3 bucket

A concrete architecture worth holding the full shape of, since it's a realistic exam scenario: Bedrock training a custom model from data stored in an S3 bucket that's encrypted with **SSE-KMS** (server-side encryption using a customer-managed KMS key).

```
Amazon Bedrock --(IAM Role)--> Amazon S3 (SSE-KMS encrypted)
                                     │
                                     └── encrypted with ──> AWS KMS Key
```

For this to actually work, **Bedrock's IAM role needs two separate grants**: access to the S3 bucket itself, *and* `kms:Decrypt` permission on the specific KMS key that encrypted the data. Missing either one independently breaks the flow — having S3 access but not KMS decrypt permission is a very common real-world misconfiguration, and shows up as an access-denied error on the KMS side even though the S3 permissions look completely correct.

## Deploying a SageMaker model inside a VPC

```
VPC
 └─ Private Subnet
     └─ (IAM Role + Security Group + Endpoint Policy)
         SageMaker Notebooks, Training Jobs, and Hosted Endpoints
                     │
                     └── reach Amazon S3 via an S3 VPC Endpoint (gateway or interface)
```

The same private-access pattern as the Bedrock example above, just applied to SageMaker's own notebook instances, training jobs, and hosted inference endpoints — all of them typically need to read training data and write model artifacts to S3, and doing that through a VPC endpoint keeps that traffic off the public internet entirely.

## Tying it together

The pattern across every one of these is the same four-part shape, repeated per service: **IAM** (who's allowed to do what), **PrivateLink/VPC Endpoints** (keep the traffic private), **CloudTrail/Config** (log and track what actually happened), and **Guardrails/KMS** (control and protect the content and data itself). Once you recognize that shape, most "how would you secure this Bedrock/SageMaker scenario" exam question reduces to picking which one of those four levers the question is actually asking about.
