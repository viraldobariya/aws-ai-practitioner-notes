# Hands-On & Production Notes (Living Doc)

This file is specifically for **your own** real hands-on work and production-grade lessons — things that go beyond Stephane's course and beyond what's needed to pass the exam. Keep adding to it as you actually do the labs (Knowledge Base setup, Guardrail creation, Agent build, fine-tuning job, etc.) — I've left placeholder sections below so we have a consistent place to put each one.

## Calling Bedrock from code [Added — starter examples, not yet your own tested work]

### boto3 — Converse API (recommended for new code)

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")

response = client.converse(
    modelId="us.anthropic.claude-sonnet-4-5-20250929-v1:0",  # example cross-region inference profile ID
    messages=[
        {"role": "user", "content": [{"text": "Summarize this claim email in 2 sentences."}]}
    ],
    inferenceConfig={"maxTokens": 500, "temperature": 0.2},
)

print(response["output"]["message"]["content"][0]["text"])
```

### AWS CLI — invoke-model

```bash
aws bedrock-runtime invoke-model \
  --model-id amazon.titan-text-express-v1 \
  --body '{"inputText": "What is AWS Bedrock?", "textGenerationConfig": {"maxTokenCount": 200}}' \
  --cli-binary-format raw-in-base64-out \
  out.json
```

## Common pitfalls when calling Bedrock from real code

- **`ValidationException: on-demand throughput isn't supported`** — you called a model's plain base ID, but that model is inference-profile-only. Fix: use the cross-region inference profile ID (e.g. `us.anthropic...` instead of `anthropic...`).
- **IAM policy only covers the source region** — if you're using a cross-region inference profile, your IAM policy needs `bedrock:InvokeModel*` allowed in **every destination region** the profile can route to, not just the region you're calling from.
- **Region mismatch** — the `boto3` client's `region_name` must match the **source** region you intend to call from; it does not need to match the destination region(s) the profile might route to.
- **Streaming + content filter** — if a Guardrail trips mid-stream, the entire response gets discarded, not just the flagged portion. Design your UI to handle a sudden empty/error response, not just a truncated one.

## Hands-on walkthroughs — fill these in as you do them

### Knowledge Base setup walkthrough
*(not yet done — add console steps, chunk-size/overlap choices you made and why, which vector store you picked and why, gotchas you hit)*

### Guardrail creation walkthrough
*(not yet done — add which content filters/PII types you configured, how you tested it, what `ContentFilteredCount` looked like after)*

### Agent build walkthrough
*(not yet done — add your Action Group definitions, Lambda functions used, how the chain-of-thought actually behaved in practice)*

### Fine-tuning job walkthrough
*(not yet done — add which technique you used, data prep steps, actual cost you saw, epochs/batch-size/learning-rate values and why)*

### Production incidents / things that bit you
*(not yet done — this is the section that will matter most a year from now: real failures, their root cause, and the fix)*
