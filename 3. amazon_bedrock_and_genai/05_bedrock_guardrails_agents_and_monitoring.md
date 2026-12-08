# Bedrock Guardrails, Agents & Monitoring

## Guardrails

Guardrails are a safety and policy layer that sits between the user and the model, checking **both input and output** — they exist to control the interaction between users and Foundation Models: filtering undesirable or harmful content, removing Personally Identifiable Information (PII), enhancing privacy, and reducing hallucinations. A blocked **input** never even reaches the model (saving the token cost of a call that was never going to be allowed through); a blocked **output** gets replaced with your own custom message instead.

A simple illustrative example: a user asks *"Suggest me something to cook tonight,"* a guardrail has blocked the topic "Food Recipes," and the response comes back as *"Sorry, but this is a restricted topic."* It's a useful reminder that guardrails block based on **your own policy**, not some universal "harmful content" list — the example topic here is completely benign in general; it's only restricted because *you* configured it that way.

Guardrails are model-independent: they work across every Bedrock model, and — via the `ApplyGuardrail` API covered below — across self-hosted and even third-party models entirely outside Bedrock, such as OpenAI and Google Gemini. That portability is also the main advantage over just writing rules into your system prompt: a guardrail is enforced as a separate, auditable layer, consistently, regardless of which model or which part of your code happens to be calling it — a system prompt rule can be argued with or jailbroken by a clever enough input, while a guardrail policy runs independently of what the model itself decides.

### The six guardrail policies

A guardrail needs at least one of the filters below, plus custom messaging for blocked prompts and blocked responses.

**1. Content filters (including prompt attacks).** Six categories — Hate, Insults, Sexual, Violence, Misconduct, and Prompt Attack — each with an independently configurable strength (None/Low/Medium/High), and settable separately for input vs. output. Works on both text and images (image content filters reached general availability in March 2025, and AWS reports blocking up to roughly 88% of harmful multimodal content this way). Higher strength means stricter filtering, but also more false positives. **Prompt Attack** specifically covers jailbreaks, prompt injection, and — on the Standard tier only — prompt *leakage* (an attacker trying to extract your system prompt); it only applies to input, and it's worth tagging the user's portion of a request distinctly in your code so your own system prompt doesn't accidentally get flagged as an attack on itself. Example: a kids' app sets every category to High; a fiction-writing app sets Violence to Low (since fiction legitimately needs some latitude) but Hate to High.

**2. Denied topics.** You describe a topic in natural language plus a few sample phrases, and Bedrock uses ML-based, meaning-based matching — so it catches paraphrases, not just exact strings. Example: a bank chatbot defines "Investment advice" as a denied topic, and it correctly blocks *"which SIP should I pick for maximum profit?"* even though that phrasing never appears in the topic definition. Write the topic description as what the topic *is*, not as an instruction like "don't talk about X" — the former is what the classifier is actually trained to match against.

**3. Word filters.** Exact-match custom words or phrases, plus a managed profanity filter. Useful for things meaning-based denied topics can't express well — competitor names, internal codenames, specific banned terms. The practical distinction: word filters = exact match; denied topics = meaning-based match. A competitor's name is a word filter; "don't discuss our unreleased roadmap" is a denied topic.

**4. Sensitive information filters (PII).** Probabilistic (ML-based) detection of standard entities — name, email, phone, address, card numbers, account numbers, country-specific IDs — plus fully custom entities defined by **regex**. Two possible actions: **Block** (reject the request/response outright) or **Mask** (replace the matched text with a placeholder like `{EMAIL}` or `{PHONE}`). Indian-specific IDs that aren't built in can be added as custom regex patterns: PAN `[A-Z]{5}[0-9]{4}[A-Z]`, Aadhaar `\d{4}\s?\d{4}\s?\d{4}`, or an internal employee ID like `EMP-\d{6}`. A sensible default split in practice: **mask** on output for things like call-center transcript summaries (names and phone numbers get redacted but the summary still reads naturally), and **block** on input for things a user should never be sending you in the first place, like a full card number.

**5. Contextual grounding checks.** Hallucination detection for RAG and summarization use cases, producing two separate scores against configurable thresholds (0–0.99): **grounding** (are the model's claims actually supported by the retrieved source?) and **relevance** (does the answer actually address the user's question?). A response scoring below either threshold gets blocked. Example: a leave-policy RAG bot adds the claim *"unused leaves carry forward to next year"* — which isn't anywhere in the source document — and the grounding check catches it before it reaches the user. This check needs an actual source to check against, so it doesn't apply to open-ended chat with no retrieved context. It's the live, per-response counterpart to the **faithfulness** metric used in offline Model Evaluation (`06_bedrock_model_evaluation.md`) — faithfulness tells you how a model performs on average across a test set; grounding checks catch it in production, one response at a time.

**6. Automated Reasoning checks.** The odd one out, and worth sitting with: this is **formal logic**, not a probabilistic ML classifier — AWS describes it as the first generative AI safeguard to use formal logic specifically to help catch hallucinations rather than statistically guess at them. You upload a policy document, Bedrock extracts a set of logical rules and variables from it (which you then refine and confirm), and every model answer gets translated into that same logical representation and checked against the rules — coming back as **valid**, **invalid**, or **valid-with-assumptions** (meaning it depends on something the policy didn't explicitly state). Example: an insurance chatbot wrongly tells a 4-month-old policyholder they can claim a pre-existing condition, when the actual policy rule requires a 24-month waiting period — Automated Reasoning flags this as invalid and names the exact rule that was violated, not just "this seems off." This is specifically built for regulated industries that need an auditable, provable reason a given answer was wrong, not just a confidence score. AWS reports accuracy figures around 99% for this feature; worth re-checking current availability before relying on it, since some documentation still lists it as a more limited or gated preview capability.

| Policy | Detects | Method | Action |
|---|---|---|---|
| Content filters | Harmful categories (hate, insults, sexual, violence, misconduct) | ML classifier, adjustable strength | Block |
| Prompt attacks | Jailbreaks, injection, leakage (Standard tier) | ML, input only | Block |
| Denied topics | Forbidden subjects, however phrased | ML, meaning-based | Block |
| Word filters | Exact words/phrases, profanity | Exact match | Block |
| Sensitive information | PII, custom regex patterns | ML + regex | Block or Mask |
| Contextual grounding | Ungrounded or irrelevant answers | Score thresholds (grounding, relevance) | Block |
| Automated Reasoning | Logical/policy rule violations | Formal logic, not ML | Flag with the violated rule, or suggest a correction |

### Other things worth knowing before using Guardrails for real

- **Blocked messaging** is configured separately for blocked inputs vs. blocked outputs — you choose what the user actually sees in each case.
- **Versions:** you edit a working draft, then publish immutable, numbered versions. Production code should reference a specific published version, not the draft, so a guardrail edit in progress never silently changes production behavior mid-flight.
- **Tiers — Classic vs. Standard:** Standard adds stronger detection generally, prompt-leakage detection specifically, and a **code domain** protection category (catching harmful content hidden in code comments, variable/function names, string literals, or outright malicious code injection, plus PII accidentally embedded in code). Standard tier commonly relies on cross-region processing — worth checking current regional requirements before assuming it's available wherever your app runs.
- **Trace** shows exactly which policy fired on a given request and why — the main debugging tool for false positives (a blocked request that shouldn't have been blocked).
- **Logging caution:** if Model Invocation Logging is enabled (see Monitoring, below), blocked content still appears as plain text in those logs — a guardrail blocking something from reaching the *user* doesn't mean it's hidden from your own *logs*.
- **Cross-account safeguards:** a central guardrail can be enforced across every OU and account in an AWS Organization, so a single security team can mandate a baseline guardrail org-wide rather than relying on every team configuring their own.
- A production lesson worth internalizing on its own: a near-zero `ContentFilteredCount` metric (covered below under CloudWatch) doesn't prove everything is clean — it might just mean your guardrail isn't catching what it should. It's worth periodically testing guardrails with a small internal set of known-bad prompts, rather than assuming "no alerts means all good." Tune by starting strict and loosening based on observed false positives, and test deliberately messy real-world input — Hinglish, typos, sarcasm, indirect phrasing — not just clean textbook examples.

### Where guardrails actually plug in

The Playground's configuration panel, `InvokeModel`/`Converse` calls, Knowledge Bases (`RetrieveAndGenerate`), Bedrock Agents, and Strands Agents/AgentCore all accept a guardrail attachment. In code:

```python
response = client.converse(
    modelId="...",
    messages=[...],
    guardrailConfig={"guardrailIdentifier": "...", "guardrailVersion": "1", "trace": "enabled"},
)
# response["stopReason"] == "guardrail_intervened" if something was blocked
```

The **`ApplyGuardrail`** API is the standalone option: it assesses content against a guardrail *without* invoking any foundation model at all. That makes it the right tool for moderating user-generated content that never goes through an LLM, checking documents for PII before they get indexed into a Knowledge Base, or applying the exact same guardrail policy to a model running entirely outside Bedrock.

```python
result = client.apply_guardrail(
    guardrailIdentifier="...", guardrailVersion="1",
    source="INPUT",  # or "OUTPUT"
    content=[{"text": {"text": "..."}}],
)
# result["action"] == "GUARDRAIL_INTERVENED" or "NONE"
# result["outputs"] holds masked text; result["assessments"] shows which policy fired
```

Also enforceable at the IAM level: the `bedrock:GuardrailIdentifier` condition key lets a policy say "this call must use this specific guardrail," rather than trusting application code alone to always remember to attach one.

### A worked example: Indian fintech support assistant

Putting the whole policy set together for a realistic case:

| Need | Policy used |
|---|---|
| Block abusive or hateful messages | Content filters: Hate and Insults set to High |
| Block jailbreak attempts | Prompt Attack set to High |
| No investment or tax advice | Denied topics |
| No competitor name-dropping | Word filters |
| Protect customer data | Mask phone numbers, emails, and PAN (custom regex); block full card numbers outright |
| No invented product features or fees | Contextual grounding (grounding threshold ~0.85, relevance ~0.5) |
| Loan eligibility must follow the official policy exactly | Automated Reasoning checks, loaded from the actual lending policy document |

The realistic rollout order: configure and test in the console → publish as version 1 → run a Model Evaluation pass specifically to check for false positives on real traffic patterns → go live, and keep watching the trace output and the `ContentFilteredCount` metric over time.

## Agents

A naming/status update worth flagging up front, since it's recent (mid-2026) and genuinely changes what you'd actually reach for in production: the Agents feature described in this file — the original Action Groups + chain-of-thought mechanism — has been renamed **Amazon Bedrock Agents Classic**, and AWS moved it to **maintenance mode** as of June 30, 2026, closed to new customers from July 30, 2026 onward. Existing agents keep running and get bug fixes/security patches, but no new features or models are being added to Agents Classic. AWS's recommended path for anything new is **Amazon Bedrock AgentCore** — a broader, model-agnostic agent platform (works with any foundation model, in or outside Bedrock) with its own managed Runtime (hosting, no infra to manage), Memory (context retained across sessions), Gateway (tool discovery/registration), Identity (agent-specific access management), and Observability (integrated with CloudWatch), plus built-in Browser and Code Interpreter tools for agents that need to act on the web or run code. The concepts below — Action Groups, Knowledge Base attachment, the reasoning loop — are still exactly how to understand agentic behavior conceptually (and still appear, in spirit, inside AgentCore), but a new production build today should be evaluated against AgentCore rather than Agents Classic.

Bedrock Agents manage and carry out multi-step tasks — infrastructure provisioning, application deployment, operational activities. They handle task coordination (performing steps in the right order, passing information correctly between them), are configured with specific pre-defined action groups, integrate with other systems, services, databases, and APIs to exchange data or trigger actions, and can lean on RAG — via attached Knowledge Bases — to retrieve information mid-task.

### How an Agent is built

An Agent is composed of two kinds of attachable capability:

**Action Groups**, backed by either an API defined via an OpenAPI schema —
```
/getRecentPurchases
/getRecommendedPurchases
/getPurchaseDetails/{purchaseId}
```
— or a Lambda function, such as a `PlaceOrderLambda` that talks to a database behind the scenes.

**Knowledge Bases**, such as a "Company return policy" document set the Agent can ground its answers or actions in.

### How the Agent actually reasons

This is the classic "reason, act, observe, repeat" agent pattern — worth walking through in plain language:

```
User sends: Prompt + conversation history + instructions + task
       ↓
Bedrock Agent (backed by a Bedrock model) starts a "chain of thought":
       Step 1 → calls an Action Group API, or searches a Knowledge Base → gets a result
       Step 2 → uses that result to decide the next step → calls again if needed
       Step 3 → ...
       Step N → has enough information
       ↓
Agent compiles: Task + all intermediate Results
       ↓
Bedrock Model produces the Final Response
       ↓
Returned to the user
```

In other words, the Agent doesn't just answer from its own knowledge — it can decide, on its own, to go look something up or trigger an action, observe what comes back, and decide whether it needs to do something else before it has enough information to answer. Each "step" in that loop is one such lookup or action plus its observation. This is exactly what sets Agents apart from a single RAG call: RAG retrieves once, up front; an Agent can retrieve or act multiple times, adaptively, based on what it learns along the way.

This loop is the real-world shape behind almost every "AI agent" product you'll hear about — not just AWS's. The same Action Group / tool-calling plus reasoning loop pattern sits behind frameworks like LangChain agents or OpenAI's function-calling agents, so understanding this diagram well pays off far beyond the exam.

## Monitoring Bedrock with CloudWatch

Bedrock integrates with CloudWatch in two main ways. **Model Invocation Logging** sends logs of every invocation to CloudWatch Logs and/or Amazon S3 — these logs can include the actual text, images, and embeddings involved, not just metadata — and you can analyze them further, or build alerting, with CloudWatch Logs Insights queries. **CloudWatch Metrics** get published automatically on every invocation; the key one to know is `ContentFilteredCount`, which tells you whether your Guardrails are actually catching and filtering things. You can build CloudWatch Alarms on top of these metrics — for instance, alerting if `ContentFilteredCount` spikes (possibly a sign of a prompt-injection attempt) or if it's suspiciously flat when you'd expect some filtering activity.

Tying this back to the Guardrails point above: treat `ContentFilteredCount` as a trend or anomaly signal — did it suddenly spike? — rather than as proof of safety on its own.
