# IAM, S3, EC2 & Lambda — Exam-Level Recap

The course is explicit about this section: it's recycled from the AWS Solutions Architect Associate and SysOps Administrator courses, and at the AI Practitioner level you only need the **service definition**, not the deep implementation detail — exam questions on these services stay high-level. Since there's already full-depth, verified coverage of every one of these services from that earlier study, this file stays intentionally short: just enough to refresh the definition and point at where the real depth already lives.

## IAM — Identity and Access Management

A global AWS service answering who you are and what you're allowed to do. A root account exists by default and should never be used day-to-day or shared. **Users** are people in your organization and can be grouped; **Groups** contain only users, never other groups; a user doesn't have to belong to a group, and can belong to several at once. **Policies** are JSON documents attached to users or groups defining their permissions — the guiding principle is always least privilege: never grant more than the user actually needs. A policy document has a `Version`, an optional `Id`, and one or more `Statement` blocks, each with an optional `Sid`, an `Effect` (`Allow`/`Deny`), a `Principal`, an `Action` list, a `Resource` list, and an optional `Condition`. **IAM Roles** exist for when an AWS service needs to perform actions on your behalf — an EC2 instance, a Lambda function, or CloudFormation assuming a role to call other AWS services, rather than embedding a user's long-term credentials inside the service.

Full depth (including policy evaluation logic, cross-account roles, resource-based vs. identity-based policies, and IAM Identity Center): `/home/viral/mydata/devops/aws developer associate/AWS-SAA-Notes/17. iam_advanced/` and `dva_04_iam_and_cli/`. Bedrock-specific IAM and credential-delivery mechanics (access keys, service-specific API keys, STS, OIDC, Roles Anywhere) are covered in full in this project's own `03. amazon_bedrock_and_genai/09_bedrock_authentication_and_access.md`.

## Amazon S3

Advertised as infinitely scaling object storage, and used as the backbone behind a huge share of AWS's own services and countless external websites. Common use cases: backup and storage, disaster recovery, archival (e.g. Nasdaq storing 7 years of data in S3 Glacier), hybrid cloud storage, application and media hosting, data lakes and big-data analytics, software delivery, and static website hosting.

Objects live inside **buckets**, which are created in a specific region (S3 only *looks* like a global service) and need a globally unique name. Objects are identified by a **key** — the full path, like `s3://my-bucket/my_folder1/another_folder/my_file.txt` — there's no real concept of "directories," just long key names containing slashes that the console UI renders as if they were folders. Max object size is 50TB, and anything over 5GB requires multi-part upload. Objects can carry metadata, up to 10 tags, and a version ID if versioning is enabled.

**Storage classes**, roughly by cost and access pattern: Standard (general purpose, 99.99% availability), Standard-IA and One Zone-IA (infrequent access, lower cost), the three Glacier tiers — Instant Retrieval (milliseconds, for data touched about once a quarter), Flexible Retrieval (expedited/standard/bulk, formerly "S3 Glacier"), and Deep Archive (cheapest, slowest, for long-term archival) — and Intelligent-Tiering, which auto-moves objects between access tiers based on actual usage, with no retrieval charges. Durability is 99.999999999% (11 nines) across every storage class; availability varies by class (Standard's 99.99% works out to roughly 53 minutes of downtime a year).

Full depth (replication, lifecycle rules, encryption, access points, presigned URLs, event notifications, and the complete pricing/cost-optimization picture): `/home/viral/mydata/devops/aws developer associate/AWS-SAA-Notes/7. s3 whole/`.

## Amazon EC2 and AWS Lambda — one line each, for the AI Practitioner level

At this exam's level you just need the shape: **EC2** is a virtual server defined by an AMI (the OS), an instance size (CPU + RAM), attached storage, security groups, and optional user data run at boot — this is the compute layer SageMaker notebooks, training jobs, and endpoints ultimately run on top of. **AWS Lambda** is serverless, Function-as-a-Service compute that scales seamlessly without you managing any servers — the common glue code layer behind automated remediation (triggered by EventBridge off a Macie or Config finding, for instance) and behind custom Action Groups in Bedrock Agents.

Full depth: `/home/viral/mydata/devops/aws developer associate/AWS-SAA-Notes/1. ec2_fundamentals/` and `2. ec2_saa_level/` for EC2; `12. serverless/lambda.md` for Lambda.
