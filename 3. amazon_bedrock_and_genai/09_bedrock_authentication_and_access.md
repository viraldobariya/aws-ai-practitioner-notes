# Bedrock Authentication & Access

This file is about one specific question: when your code calls Bedrock, how does AWS know who you are and what you're allowed to do — and what are the actual mechanisms that get a credential into your running code in the first place? None of this is Bedrock-specific at its core (it's general AWS IAM), but it's written from the angle of calling Bedrock, since that's the concrete case that motivated digging into it properly.

## The two questions IAM always answers

**IAM (Identity and Access Management)** answers two questions on every single request: **who are you** (authentication) and **what can you do** (authorization). An **API key**, in the general industry sense, is just a secret string a *program* uses to prove its identity when calling an API — the code equivalent of a username and password. It mainly handles authentication; separate roles/policies attached to that identity handle authorization. Different platforms implement this differently — IBM Cloud ties API keys to a user or service ID and usually exchanges them for a short-lived token; AWS uses access keys (and, more recently, service-specific API keys — see below); Google Cloud's plain API keys mostly just identify a project for billing and quota purposes, with real access control living in separate service accounts; and AI platforms like Anthropic or OpenAI use keys mainly to identify your account for usage and billing. The universal best practices are the same everywhere: never put a key in code or a public repo, use environment variables or a secrets manager instead, grant least privilege, rotate regularly, revoke anything that leaks, and prefer short-lived credentials over long-lived ones whenever the platform offers that choice.

## AWS IAM access keys

The long-term credential AWS gives programs, scripts, and the CLI. Two parts: an **access key ID** (e.g. `AKIAIOSFODNN7EXAMPLE`, a public identifier, like a username) and a **secret access key** (40 characters, like a password — shown only once at creation; if you lose it, you create a new one, you can't retrieve the old one). Both belong to a specific **IAM user** (or, strongly discouraged, the root user). AWS caps this at **two active access keys per user**, specifically to enable safe rotation: create the second key, switch your applications over to it, then deactivate and delete the first.

A key carries no permissions of its own — it inherits whatever policies are attached to the user, directly or via a group. Under the hood, the CLI and SDKs use the key ID and secret to cryptographically sign every request (**Signature Version 4**, SigV4); the secret itself is never sent over the network, only the resulting signature, which AWS verifies to identify the caller and check their policies.

AWS's own current guidance is to **avoid long-term access keys whenever an alternative exists** — they never expire on their own, which makes them a common root cause behind real breaches. Good practice: never create root-user access keys, grant least privilege, store keys in `~/.aws/credentials`, environment variables, or Secrets Manager (never hardcoded), rotate on a schedule, use the IAM console's "last used" information to find and remove stale keys nobody's actually using, and if a key does leak, deactivate it immediately and check CloudTrail for what it was used for while compromised.

## Bedrock's own service-specific API keys

Beyond the general-purpose access key, IAM users can also get **API keys scoped to one specific AWS service** — and Amazon Bedrock was the first major service to support this.

- **Long-term API keys** — generated via IAM **service-specific credentials**, usable with only that one service (so a leaked Bedrock key can't touch anything else in the account). Up to **two long-term Bedrock API keys per IAM user**, again for rotation. Can be given an explicit expiration time. Sent as a **bearer token** in a request header, rather than signing each request the SigV4 way.
- **Short-term API keys** — a pre-signed URL using SigV4, generated client-side.

**Console path:** IAM → select the user → **Security credentials** tab → **API keys for Amazon Bedrock** → Generate API Key. Doing this from the **Bedrock console** instead auto-creates an IAM user named `BedrockAPIKey-xxx` with the `AmazonBedrockLimitedAccess` managed policy attached — a quick path for prototyping, but worth knowing it's creating a new IAM user behind the scenes, not just a key.

**CLI equivalents:**
```bash
aws iam create-service-specific-credential --user-name <user> --service-name bedrock.amazonaws.com --credential-age-days 30
aws iam list-service-specific-credentials
aws iam update-service-specific-credential --status Inactive   # or Active
aws iam delete-service-specific-credential
```

A policy condition key, `iam:ServiceSpecificCredentialAgeDays`, lets you enforce a maximum key lifetime at creation time. One IAM policy-writing gotcha: if you deny `iam:CreateServiceSpecificCredential` without scoping it with the `iam:ServiceSpecificCredentialServiceName` condition, you also accidentally block service-specific credentials for *other* services that use the same mechanism, like CodeCommit and Keyspaces.

AWS's own stated position: **long-term API keys carry meaningfully higher risk than short-term ones** — prefer short-term where your tooling supports it, and set an expiry on any long-term key you do create.

## Industry-standard production auth for Bedrock

The real standard for production Bedrock access is **IAM roles + temporary STS credentials + SigV4 signing**. API keys are a convenience option for cases where that pattern isn't practical — not the recommended default.

**Authentication:** your code runs *under* an IAM role, and the SDK's default credential chain picks up short-lived credentials automatically — there's no stored secret anywhere in your code or config.

**Authorization (least privilege, in practice):** grant only `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` rather than `bedrock:*`, and scope the policy's resource to specific model or inference-profile ARNs rather than `*`. Larger organizations layer on **Service Control Policies (SCPs)** to block unapproved models or regions account-wide, and **VPC endpoints (PrivateLink)** to keep Bedrock traffic entirely off the public internet. CloudTrail logs every call regardless.

**When a Bedrock API key genuinely fits:** quick prototyping, or a tool that only knows how to send a bearer token and has no support for SigV4/STS at all. Even then, prefer the short-term variant, set an expiry on any long-term key you're forced to create, and tightly restrict who in the account can create one in the first place.

**Apps with their own end users:** end users never get handed AWS credentials or a Bedrock API key, full stop. They authenticate to *your* application (via Cognito, Okta, Entra ID, or similar), your backend checks what that specific user is allowed to do, and only then does your backend call Bedrock using its **own** IAM role — which is also where you'd add per-user rate limits, usage logging, and guardrail enforcement.

### How IAM roles actually deliver a credential, depending on where the code runs

Every role has a **trust policy** (who/what is allowed to assume it — a specific AWS service, or a specific external identity) and a **permissions policy** (what it's allowed to do once assumed). **AWS STS** checks the trust policy and hands back a temporary **access key ID + secret access key + session token**, typically valid from 15 minutes up to 12 hours. The SDK picks these up automatically — and because they expire quickly, a leaked temporary credential is only useful for a short window.

| Where code runs | How it proves its identity | Mechanism |
|---|---|---|
| EC2 | Instance assumes an instance-profile role | Credentials served via **Instance Metadata Service (IMDS)** at `169.254.169.254` (link-local, reachable only from inside the instance). **IMDSv2** requires a PUT request for a session token first, specifically to block SSRF attacks from exfiltrating credentials through a vulnerable app |
| Lambda | Function assumes its execution role (trust policy allows only `lambda.amazonaws.com`) | Credentials injected as environment variables: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` |
| ECS | Task assumes a task role | ECS agent serves credentials from `169.254.170.2`; each task gets a unique, unguessable URI path (`AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`), so tasks on the same host can't read each other's credentials |
| EKS | Pod's Kubernetes service account is linked to an IAM role | **Pod Identity** (newer, simpler — a node agent serves credentials only to pods using the linked service account), or **IRSA** (pod gets a signed JWT for its service account, presents it to STS via `AssumeRoleWithWebIdentity`, STS verifies it against the cluster's OIDC provider) |
| Developer laptop / CLI | Human login with MFA, via a central identity provider | **IAM Identity Center** (formerly AWS SSO) — see below |
| GitHub Actions, GitLab CI, another cloud's workload | Platform-issued signed JWT | **OIDC federation** — see below |
| On-premises servers, no OIDC provider available | X.509 certificate from your own CA | **IAM Roles Anywhere** — see below |

**IAM Identity Center** gives people a single login across every AWS account they touch, connected either to a company identity provider (Okta, Entra ID, Google Workspace) or its own built-in directory. Admins define **permission sets** (e.g. "BedrockDeveloper") assigned to users or groups per account — each one becomes, behind the scenes, an ordinary IAM role in that account. The `aws sso login` flow: browser login through the IdP (enforcing MFA and whatever other company policy applies) → the CLI receives a cached SSO access token → that token gets exchanged for temporary role credentials whenever actually needed. No permanent keys ever sit on a laptop, and disabling a user in the identity provider cuts off their AWS access everywhere at once.

**OIDC federation** lets an external identity provider — GitHub Actions, GitLab CI, Kubernetes, another cloud — vouch for a workload by issuing it a signed JWT, which AWS can trust without ever storing a long-lived secret for that workload. The GitHub Actions version: register GitHub's OIDC provider (`token.actions.githubusercontent.com`) in IAM once, create a role whose trust policy accepts GitHub's tokens with conditions on `aud` (`sts.amazonaws.com`) and — critically — `sub` (e.g. `repo:my-org/my-repo:ref:refs/heads/main`), and each workflow run then gets its own short-lived signed token describing exactly that run (repo, branch, environment), which it presents to STS via `AssumeRoleWithWebIdentity`. No GitHub secret is stored anywhere, and a fork or a different branch simply can't assume the role. The one thing worth getting right every time: the `sub` condition — missing it, or making it too broad, means *any* repository under that GitHub org (or worse) could assume your role.

**IAM Roles Anywhere** covers servers that have no OIDC provider at all — on-premises machines, traditional data centers — using the same X.509 certificate technology that underlies HTTPS. You register a **trust anchor** (your own CA, or AWS Private CA), create a **profile** listing which roles that trust anchor is allowed to assume, and each server gets its own certificate plus private key from that CA. A credential helper on the server signs a request with its private key; AWS verifies the certificate chains back to the trust anchor and returns temporary credentials. The private key never leaves the server — ideally it's stored in hardware (a TPM or HSM) — and certificates can simply be revoked or left to expire, the same way any other PKI works.

The common thread across every one of these mechanisms: **long-lived secrets get eliminated or replaced by something that's genuinely harder to steal**, and in every case AWS only ever hands back short-lived, automatically-expiring credentials.

## A permissions gotcha worth repeating here: Converse has no IAM action of its own

Covered in full in `01_bedrock_overview_and_model_playground.md`, but worth having in this file too since it's purely an IAM/permissions point: there is **no separate `bedrock:Converse` permission**. `Converse` requires `bedrock:InvokeModel`, and `ConverseStream` requires `bedrock:InvokeModelWithResponseStream` — the exact same actions `InvokeModel` and `InvokeModelWithResponseStream` require directly. Denying `bedrock:InvokeModel` on a model blocks it through both APIs at once; there's no bypass by switching which one you call.
