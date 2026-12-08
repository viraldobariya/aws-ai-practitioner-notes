# Bedrock Model Evaluation

## What it's for

Evaluations exist to answer one question with a dataset instead of gut feeling: is this model — or this RAG system — actually good enough, and how does it compare against the alternatives? You can evaluate foundation models, Marketplace models, your own customized models, imported models, prompt routers, and models running on Provisioned Throughput — plus Knowledge Bases and even RAG systems running entirely outside Bedrock.

Two separate families exist, because they're testing two different things:

| Family | Tests | Available methods |
|---|---|---|
| Model evaluation | How well a model answers prompts | Programmatic (automatic), LLM-as-a-judge (automatic), Human (manual) |
| RAG evaluation | A Knowledge Base's (or custom RAG system's) retrieval and generated answers | Always LLM-as-a-judge — either retrieve-only or retrieve-and-generate |

The common mechanics across both: a JSONL dataset in S3 (or a built-in dataset), an IAM service role, your choice of model(s)/Knowledge Base, metrics, an S3 output location, then a run → a console report plus raw S3 output files → and the ability to **compare jobs**, so you can see the effect of a specific change rather than just one number in isolation.

## Programmatic evaluation

The cheapest, fastest, most reproducible option — traditional NLP metrics (BERTScore, F1, exact match) computed automatically. Can't judge subjective quality, but costs nothing beyond the inference itself.

**Metric categories:** Accuracy (how close the answer is to a reference), Robustness (how stable the answer stays under prompt perturbations — typos, case changes — measured as a delta from the clean-prompt score), and Toxicity.

Each job covers exactly **one task type**, and the metric used depends on which:

| Task type | Accuracy metric | Robustness metric | Toxicity |
|---|---|---|---|
| General text generation | Real World Knowledge score | Word error rate | Yes |
| Summarization | BERTScore | BERTScore + deltaBERTScore | Yes |
| Question & answer | NLP-F1 | F1 + deltaF1 | Yes |
| Text classification | Classification accuracy | Accuracy + delta | — |

Bedrock also ships **built-in datasets** (down-sampled to 100 prompts each) so you don't have to build your own just to run a sanity check: TREX (Wikipedia knowledge triples), BOLD (fairness across profession, gender, race, religion, politics), RealToxicityPrompts, WikiText2, Gigaword (news headlines → summarization), BoolQ (yes/no Q&A), NaturalQuestions (real Google search queries), TriviaQA, and Women's E-Commerce Clothing Reviews (classification). Your own dataset just needs the shape `{"prompt": "...", "referenceResponse": "...", "category": "..."}` — `category` is optional, but when present it unlocks a per-group score breakdown (useful for checking if accuracy quietly drops for one customer segment or language).

**Worked example:** a bank's FAQ chatbot compared on real support questions — Nova 2 Lite scores a higher F1 (raw accuracy), but Claude shows a smaller deltaF1 (it degrades less under typos and sloppy phrasing). For a mobile-first product where users type messily, that robustness gap can matter more than the raw accuracy difference.

## Human evaluation

For subjective qualities programmatic metrics can't capture — brand voice, empathy, cultural fit — or custom criteria like "relevance" or "style" defined in your own words. Reviewed by your own team, or by AWS-managed evaluators. Rating methods include thumbs up/down, a Likert scale, side-by-side comparison (typically up to two models at once), choice buttons, or ordinal ranking.

**Worked example:** a Gujarati-language news app has editors rate generated summaries on fluency (Likert scale), faithfulness to the source (thumbs up/down), and which of two candidate summaries they'd actually publish (side-by-side). This is the most trustworthy option for genuinely subjective quality, but also the slowest and most expensive.

## LLM-as-a-judge

A second model scores each response and explains its reasoning — one model is the **generator**, a separate one is the **evaluator/judge**. AWS claims this reaches human-like judgment quality at up to roughly 98% lower cost than full human evaluation; Bedrock maintains the judge models and their rubrics, which are published rather than hidden.

**Built-in metric categories:** Quality (Correctness, Completeness, Faithfulness, Helpfulness, Logical coherence, Relevance, Readability), Instruction & style (Following instructions, Professional style and tone), and Responsible AI (Harmfulness, Stereotyping, Answer refusal). Jobs are capped at 1,000 prompts, and only one model is evaluated per job — compare models by running separate jobs and looking at them side by side.

You can also write **custom metrics** — your own judge prompt, from a template or from scratch, using variables like `{{prompt}}`, `{{prediction}}`, and `{{context}}`, reusable across future jobs. Example: a fintech defines a "Regulatory compliance" custom metric, scored 1–5, specifically for its own domain.

Two caveats worth internalizing before trusting this blindly: **judge bias** — a judge model tends to systematically favor longer answers, or answers written in its own particular style — so spot-check judge scores against human review periodically; and avoid using the **same model** as both generator and judge, since a model tends to rate its own outputs more favorably than it should.

### Does a reference response matter?

This trips people up, since the requirement is different for every method:

- **Programmatic:** effectively required for Accuracy and Robustness (F1/BERTScore need something to compare against) — not needed at all for Toxicity.
- **LLM-as-a-judge:** optional. If supplied, it's used specifically for Correctness and Completeness scoring. Helpfulness, coherence, and harmfulness never need one.
- **Human:** optional.
- **RAG evaluation:** ground truth — the expected retrieved text and the expected final response — is expected in the dataset.

## RAG evaluation

RAG can fail in exactly two places, and the evaluation modes map directly onto that split:

- **Retrieve-only** — scores just the retrieved chunks/context (not citations): **context relevance** and **context coverage**. This is how you isolate a retrieval problem from a generation problem.
- **Retrieve-and-generate** — scores the full pipeline end to end: correctness, completeness, helpfulness, faithfulness, harmfulness, and **citation precision/coverage**.

The HR Knowledge Base example from `04_bedrock_rag_and_knowledge_bases.md` is the canonical case for why this split matters: a retrieve-only run revealed low context coverage caused by tables being split mid-row during parsing — not a model problem at all. Fixing the chunking/parsing strategy and re-running the evaluation confirmed the fix, without ever touching the generation model. This evaluation mode is what actually drives most of the Knowledge Base tuning decisions — chunk size, embedding model choice, number of results returned, whether to add reranking.

## Bring Your Own Inference (BYOI)

You can evaluate any model running anywhere — including entirely outside Bedrock — by including its already-generated answers directly in a `modelResponses` field (required for a BYOI job); Bedrock only scores them, it never calls that model itself. This is the tool for, say, comparing a model hosted on another cloud, or running fully on-premises, against the exact same judge metrics you're using for your Bedrock models.

## A worked example tying metrics together: e-commerce personalization

1. **Data collection:** users generate clickstream data (pages/products browsed), cart data (added items, even if not bought), purchased items, and customer feedback (ratings, reviews, reactions) — together forming a customer profile.
2. **The generative AI model produces** dynamic product descriptions tailored per customer (the same shoe described as "lightweight for marathon training" vs. "comfortable for all-day walking," depending on the profile) and personalized product display/recommendations based on that profile.
3. **Automated evaluation** compares these outputs against known-good reference examples: ROUGE and BLEU get applied to the product descriptions, and BERTScore gets applied to the product display/recommendation path.
4. **A feedback loop** sends scores to the monitoring team, who improve the system; new behavior and feedback flow back into the data pipeline, and the cycle — generate, evaluate, improve, collect, generate — repeats.

## The classic automated text-similarity metrics, in full

These predate (and still complement) programmatic evaluation's built-in Accuracy metrics above, and come up constantly in both the exam and real evaluation work:

| Metric | Measures | Matching style | Classic use |
|---|---|---|---|
| ROUGE | Recall / coverage | Exact word/n-gram overlap | Summarization |
| BLEU | Precision / accuracy | Exact n-gram overlap + brevity penalty | Translation |
| BERTScore | Semantic/meaning similarity | Embeddings + cosine similarity | Paraphrase-aware evaluation |
| Perplexity | How well the model predicts the next token (lower is better) | — | General language-modeling quality |

**ROUGE** (Recall-Oriented Understudy for Gisting Evaluation) is recall-oriented — it asks whether the output covers the important content of the reference. ROUGE-N measures overlapping n-grams between reference and generated text; ROUGE-L measures the longest common subsequence between them.

```
ROUGE-N (recall) = overlapping n-grams / total n-grams in reference
```

**BLEU** (Bilingual Evaluation Understudy) is precision-oriented — how much of what the model wrote actually matches the reference — combining n-grams (1 through 4 together) with a brevity penalty so a model can't game the score by writing suspiciously short outputs.

```
BLEU precision = overlapping n-grams / total n-grams in generated text
```

**BERTScore** fixes the exact-word-match weakness ROUGE and BLEU both share — `"affordable"` vs. `"budget-friendly"` counts as a match in meaning. It embeds both texts with a pre-trained BERT model and computes cosine similarity between the embeddings.

**Perplexity** measures how well the model predicts the next token in a sequence — lower means the model was "less surprised" by the actual next token. It's a general-purpose language-modeling signal, not tied to a specific task the way summarization or translation metrics are.

## Business metrics — a level above the statistical scores

ROUGE, BLEU, and BERTScore tell you whether the text itself is good. A separate set of business metrics tells you whether the GenAI feature is actually working *for the business*:

- **User Satisfaction** — gathering user feedback and assessing satisfaction with model responses, e.g. satisfaction surveys on an e-commerce platform's AI features.
- **Average Revenue Per User (ARPU)** — average revenue per user attributable to the GenAI app, e.g. tracking whether an AI feature actually lifts revenue per user.
- **Cross-Domain Performance** — how well the model performs across genuinely different task domains, e.g. a multi-domain e-commerce platform spanning electronics, clothing, and groceries.
- **Conversion Rate** — whether recommended or generated outcomes actually lead to the desired action, like a purchase.
- **Efficiency** — the model's efficiency in computation and resource utilization, e.g. improving production-line efficiency in a manufacturing use case.

In a real product, you need both kinds of metric together: a model can score very well on BERTScore and still tank conversion rate if the generated copy is technically accurate but just not persuasive or useful to the customer.

## Practical: running an evaluation

**Console:** Evaluations → Create → choose type (model or RAG) → models/Knowledge Base (plus an evaluator model, for LLM-as-a-judge jobs) → task type and metrics → dataset and output S3 location → IAM role → review the report (radar chart, per-metric breakdown, individual examples with the judge's own reasoning attached).

**API:** `create_evaluation_job` on the `bedrock` boto3 client, with `evaluationConfig` (task type, dataset, metrics such as `Builtin.Accuracy`), `inferenceConfig` (model ID and inference parameters), `outputDataConfig`, and `roleArn`.

A couple of practical defaults worth keeping: use **temperature 0** for evaluation runs, so re-running the same job gives consistent, comparable results rather than noise from sampling randomness; and if the model under test uses a cross-region inference profile, remember the IAM role needs permissions in every destination region the profile can route to, same as any other Bedrock call.

## Choosing a method

| Need | Method |
|---|---|
| Cheap, objective benchmark | Programmatic |
| Subjective, high-trust judgment | Human |
| Human-like quality at scale, lower cost | LLM-as-a-judge |
| Business-specific grading criteria | LLM-as-a-judge + custom metrics |
| Diagnose a RAG *search* problem specifically | Retrieve-only |
| Judge full RAG answer quality end to end | Retrieve-and-generate |
| Evaluating a model that isn't on Bedrock at all | BYOI |

A sensible overall pattern: shortlist candidates cheaply with programmatic or LLM-as-a-judge evaluation, bring in humans only for the finalists, and re-run the same evaluation after every meaningful change to catch regressions before they reach production.

**Quick recall for the exam:** ROUGE maps to summarization and recall, BLEU maps to translation and precision, BERTScore maps to semantic meaning, and Perplexity maps to raw language-modeling quality.
