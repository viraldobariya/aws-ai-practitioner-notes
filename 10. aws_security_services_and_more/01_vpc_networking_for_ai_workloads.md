# VPC & Networking for AI Workloads

The course is explicit that VPC deserves deep treatment in the Solutions Architect Associate and SysOps Administrator exams, but at the AI Practitioner level you only need four specific pieces: VPCs, Subnets, Internet Gateways & NAT Gateways, and VPC Endpoints & PrivateLink. Exam questions that touch VPC at this level are almost always about one scenario: **deploying models privately, or accessing AWS services without going over the public internet.**

## The building blocks, quickly

A **VPC** (Virtual Private Cloud) is a private network, regional in scope, where you deploy your resources. **Subnets** partition that network, scoped to a single Availability Zone — a **public subnet** has a route to the internet; a **private subnet** doesn't. An **Internet Gateway** is what lets instances in public subnets reach the internet at all; a **NAT Gateway** (AWS-managed) lets instances in *private* subnets reach the internet (for things like pulling package updates) while remaining otherwise unreachable from the outside.

Full networking depth (CIDR ranges, NACLs vs. security groups, VPC peering, Transit Gateway, Direct Connect, Site-to-Site VPN, flow logs, and troubleshooting): `/home/viral/mydata/devops/aws developer associate/AWS-SAA-Notes/19. networking_vpc/`.

## VPC Endpoints & PrivateLink — the part that's actually new here

By default, AWS services are reached over the public internet, even when you're calling them from inside AWS. An application deployed in a private subnet with no internet access simply can't reach them that way at all — which is exactly the problem **VPC Endpoints** solve: they let you access an AWS service privately, without the traffic ever leaving the AWS network, usually powered under the hood by **AWS PrivateLink**.

Two concrete examples worth holding onto, since they're the exact shape the exam uses:

- An application deployed in a VPC can reach a **Bedrock model** privately through a Bedrock VPC endpoint (an *interface* endpoint, powered by PrivateLink) — the request never touches the public internet at all.
- A **SageMaker notebook** can reach **Amazon S3** data privately through an S3 *gateway* endpoint (S3 also offers an interface endpoint as an alternative).

The practical distinction worth knowing: a **gateway endpoint** (S3 and DynamoDB only) is a route-table entry with no PrivateLink involved and no hourly cost; an **interface endpoint** (everything else, including Bedrock and most other services) is an actual elastic network interface in your subnet, powered by PrivateLink, and does carry an hourly + per-GB charge.

## Why this matters specifically for AI workloads

This isn't networking theory for its own sake — it's the concrete architecture behind "how do I run GenAI or ML workloads without any of my data or API calls crossing the public internet," which is a real, common requirement in regulated industries:

- **Accessing a Bedrock model from inside a VPC:** your application sits in a private subnet, with no direct internet route; it reaches a Bedrock VPC Endpoint (governed by an endpoint policy and a security group), which — powered by PrivateLink — reaches the Bedrock model directly, entirely inside AWS's network.
- **Deploying a SageMaker model inside a VPC:** SageMaker notebooks, training jobs, and hosted endpoints all sit inside a private subnet, behind an IAM role and a security group, and reach S3 (for training data and model artifacts) through an S3 VPC endpoint rather than over the public internet.

The production-level payoff of this architecture: it satisfies data-residency and "never touch the public internet" compliance requirements (the same kind of requirement that shows up around cross-region inference profiles in `02. introduction_to_aws_and_cloud/` and `03. amazon_bedrock_and_genai/02_bedrock_throughput_pricing_and_inference_profiles.md`), while adding essentially no application-code changes — the endpoint and its policy do the enforcement, not your app logic.
