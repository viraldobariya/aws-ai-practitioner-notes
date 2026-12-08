# Amazon Q Developer

## What it is

Amazon Q Developer is AWS's AI coding companion — comparable in spirit to GitHub Copilot — plus a broader assistant for understanding and operating your actual AWS account. It's worth treating these as two related but distinct jobs it does:

**As a coding assistant:** real-time code suggestions and completions across 25+ languages (Java, JavaScript, Python, TypeScript, C#, and more), inline chat against selected code, and project-wide context awareness so suggestions reflect your actual codebase rather than generic patterns. Beyond simple autocomplete, it runs as a genuine **software agent**: given a natural-language feature request, it can produce a multi-file implementation plan and — once you approve it — carry out the code changes and write tests itself. It also handles larger, higher-effort jobs: automated code review, unit test generation, in-depth documentation generation (including data-flow diagrams), infrastructure-as-code generation (CloudFormation, CDK, Terraform), and **code transformation** — upgrading old Java application versions, converting embedded Oracle SQL to PostgreSQL, and porting .NET Framework applications to cross-platform .NET. Security scanning is built in throughout: it flags vulnerabilities like exposed credentials and log injection and suggests fixes, both during ordinary coding and during a review pass.

**As an AWS account assistant:** answering questions about AWS documentation and helping you pick the right service for a task, answering questions about the actual resources running in your account ("list all of my Lambda functions in us-east-1"), suggesting the specific CLI commands to run to make a change, and helping with cost/billing analysis, error diagnosis, and general troubleshooting. This side of Q Developer isn't tied to an IDE at all — it shows up in the AWS Management Console itself, and separately **in chat tools**: it's available directly inside **AWS Chatbot** (the service that posts AWS notifications into Slack or Microsoft Teams), where it can help troubleshoot issues, explain alarms or security findings, and suggest remediation steps right inside the channel your team is already watching.

## Where it plugs into specific AWS services

Beyond the general IDE and console experience, Q Developer (or an "Amazon Q for X" variant of it) shows up embedded directly in a few specific services, doing a task-specific version of the same underlying job:

- **AWS Glue** — chat-based help answering general Glue questions and linking to documentation, generating or explaining ETL (Extract, Transform, Load) code, and troubleshooting failed Glue jobs with step-by-step root-cause guidance.
- **Amazon Redshift** — natural-language-to-SQL in the Query Editor, so you can ask a data question in plain English and get back a runnable query.
- **Amazon SageMaker** (Studio and Canvas) — in-context assistance while building and training models.
- **Amazon EC2** — recommends instance types suited to a described workload; you can describe your requirements in natural language ("I need something for a memory-heavy batch job that runs nightly") instead of manually comparing instance families.

## IDE integrations

Q Developer integrates directly into common IDEs — Visual Studio Code and Visual Studio being the ones the course calls out specifically — adding AWS-aware chat, code completion and generation, security vulnerability scanning, and debugging/optimization suggestions right where you're already writing code, rather than requiring a separate browser tab.

## A significant, recent lifecycle change: the move to Kiro

This is genuinely important production/planning information, not just exam trivia, and it's recent enough that it's worth stating plainly: AWS has announced it will **discontinue support for the Amazon Q Developer IDE plugins on April 30, 2027**, directing users instead toward **Kiro** — AWS's separate, newer agentic IDE — for the equivalent (and expanding) set of capabilities, including agentic coding, chat, and MCP support. New signups for Q Developer IDE accounts and subscriptions closed in May 2026; existing paid subscribers keep access to the plugins until the April 2027 cutoff, and the plugins remain listed on the IDE marketplaces in the meantime with a deprecation notice pointing at Kiro. AWS's own upgrade path is designed to carry settings across automatically — after upgrading, Amazon Q components are meant to map onto their Kiro equivalents rather than starting from zero.

What's **not** affected by this sunset is worth being equally clear about: this is specifically the **IDE plugin and paid coding subscription** side of Q Developer. The console-based assistant, the AWS Chatbot integration, and the other embedded "Amazon Q for X" integrations above are a separate part of the product and aren't part of this particular wind-down. If you're setting up a new team's tooling today, the practical takeaway is to look at Kiro directly for the IDE coding-assistant role, while still reaching for Q Developer's console/chat capabilities as before — and to re-check AWS's own Q Developer and Kiro pages before committing to either, since this transition is still actively unfolding.

## Data use — worth knowing before rolling this out to a team

Per Q Developer's own FAQ: unless a user or organization explicitly opts out, content you send through Q Developer may be used to help improve AWS's underlying foundation models — and this applies even on the Free tier, not just paid plans. For a team working with any proprietary or sensitive code, this is a setting worth checking and consciously deciding on (via the appropriate opt-out/data-sharing configuration) before broad rollout, rather than assuming the default is automatically acceptable.
