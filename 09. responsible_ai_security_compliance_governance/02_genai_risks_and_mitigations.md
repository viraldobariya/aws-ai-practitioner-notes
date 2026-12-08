# GenAI Risks & Mitigations

Generative AI's own strengths — adaptability, responsiveness, simplicity, creativity, data efficiency, personalization, scalability — come paired with a distinct set of risks that don't really exist in classical ML the same way: regulatory violations, social risks, data security and privacy concerns, toxicity, hallucinations, interpretability gaps, nondeterminism, and plagiarism/cheating concerns. This file works through the named risks the course calls out individually, plus the specific prompt-based attack patterns worth knowing by name.

## Toxicity

Generating content that's offensive, disturbing, or inappropriate. The hard part isn't detecting obviously toxic content — it's that **defining "toxic" at all is genuinely contested**: where's the line between restricting toxic content and outright censorship? What about a direct quotation of someone saying something toxic — should that be filtered too, even though the model is just reporting it rather than endorsing it? There's no universally correct answer; it's a policy decision your organization has to make deliberately rather than something a vendor can set correctly on your behalf by default.

**Mitigation:** curate training data in advance by identifying and removing offensive phrases, and use guardrail models at inference time to detect and filter unwanted content — this is exactly what Bedrock Guardrails' content filters do (see `05_bedrock_guardrails_agents_and_monitoring.md`).

## Hallucinations

Assertions or claims that sound confident and true, but are factually incorrect. This is a direct structural consequence of how LLMs generate text — next-word probability sampling (see `00_genai_concepts_and_fundamentals.md` in the Bedrock module) can produce a plausible-sounding continuation that simply never happened, with no internal signal distinguishing "this is something I actually learned" from "this is a statistically likely-sounding sentence."

**Mitigation:** educate users that generated content must be checked, not trusted at face value; verify important claims against independent sources; and mark generated content as unverified so users know verification is actually necessary before acting on it. At a system level, RAG (grounding answers in retrieved real documents) and Bedrock's contextual grounding checks are the concrete engineering mitigations — but user education remains necessary regardless, since no mitigation is 100% reliable.

## Plagiarism and cheating

A genuinely unresolved social debate rather than a solved technical problem: GenAI can write college essays, job-application writing samples, and other content in ways that raise questions about academic and professional integrity. It's hard to trace a specific LLM output back to a definitive "this came from AI" verdict, which is exactly why AI-content-detection tools exist — and why none of them are fully reliable. This one doesn't have a clean AWS-service mitigation; it's included here mainly because it shows up as an exam topic under "challenges of generative AI," and because it's a real governance conversation many organizations are actively having around acceptable AI use.

## Prompt misuses — named attack patterns

These are the specific, named ways a generative AI system can be deliberately attacked or misused through its prompt interface, each with its own distinct mechanism:

- **Poisoning** — intentionally introducing malicious or biased data into a model's *training* dataset, so the resulting model produces biased, offensive, or harmful outputs — intentionally or not. This is a training-time attack, not a prompt-time one; the damage is baked into the model before it ever serves a single request.
- **Hijacking and prompt injection** — influencing a model's output by embedding specific instructions within the prompt itself, hijacking the model's behavior so it produces outputs aligned with the attacker's intent rather than the application's (generating misinformation, or even malicious code). This is the attack Bedrock's Guardrails "Prompt Attack" content-filter category exists specifically to catch.
- **Exposure** — the risk of a model revealing sensitive or confidential information it picked up during training or from earlier context in the same session, leading to data leaks or privacy violations. A classic example: a poorly designed recommendation prompt that ends up restating a specific customer's purchase history and personal details back in its response, when it should have stayed generic.
- **Prompt leaking** — the unintentional disclosure of the prompts or system instructions a model was actually given, which can expose confidential internal instructions or reveal exactly how the application works internally. Bedrock Guardrails' Standard tier specifically adds detection for this (prompt leakage), on top of the general Prompt Attack category.
- **Jailbreaking** — deliberately circumventing a model's built-in ethical and safety constraints (content filtering, restricted access to sensitive information) to gain unauthorized access or functionality the model's designers intended to block. "Many-shot jailbreaking" — stuffing a long context window with many examples of the undesired behavior to gradually erode the model's refusal — is a well-documented real-world technique in this category.

Production insight tying all of this together: every one of these prompt-based attacks is exactly what Bedrock Guardrails' content filters, denied topics, and sensitive-information filters exist to catch at the application layer (full depth in `05_bedrock_guardrails_agents_and_monitoring.md`) — this file is the "why these categories exist and what they're actually defending against" companion to that one, not a duplicate of it.
