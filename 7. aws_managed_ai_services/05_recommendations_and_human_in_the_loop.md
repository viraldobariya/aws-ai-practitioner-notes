# Recommendations & Human-in-the-Loop: Personalize, Mechanical Turk, and A2I

## Amazon Personalize — real-time recommendations

Personalize is a fully managed ML service for building real-time, personalized recommendations — the same underlying technology Amazon.com itself uses for product recommendations. You don't build, train, or deploy any ML yourself; you feed it user behavior and interaction data (historical data from S3, or real-time events via API) and it exposes a personalized recommendation API your application calls directly. The pitch AWS makes, and a genuinely accurate one: implement this in days, not months, compared to building a recommendation engine from scratch.

Integration points cover the places recommendations actually get surfaced in a real product: websites and apps, mobile apps, SMS, and email marketing systems. The classic example: a customer buys gardening tools, and Personalize's output steers future recommendations toward seeds or outdoor décor, based on the patterns it learned from everyone else's purchase history, not a hand-written rule.

### Recipes

A **recipe** is an algorithm pre-built for a specific recommendation shape — you still have to supply a training configuration on top of it, but you don't design the underlying algorithm. The recipe categories worth knowing:

| Recipe type | What it recommends | Example recipe |
|---|---|---|
| `USER_PERSONALIZATION` | Items for a specific user | User-Personalization-v2 |
| `PERSONALIZED_RANKING` | Re-ranks a given list of items for a user | Personalized-Ranking-v2 |
| `POPULAR_ITEMS` | Trending or generally popular items | Trending-Now, Popularity-Count |
| `RELATED_ITEMS` | Items similar to a given item | Similar-Items |
| `PERSONALIZED_ACTIONS` | The next best action for a user | Next-Best-Action |
| `USER_SEGMENTATION` | Groups of users sharing an affinity | Item-Affinity |

Exam shorthand worth remembering: recipes and Personalize are, specifically, about **recommendations** — nothing here overlaps with the general classification/entity-extraction world of Comprehend.

**Production insight:** Personalize needs a meaningful volume of interaction data to actually learn useful patterns — it's not the right tool for a brand-new product with no usage history yet (the classic "cold start" problem). For that early stage, the `POPULAR_ITEMS` recipe or a simple rule-based fallback is often the practical bridge until there's enough real interaction data for personalization to actually outperform it.

## Amazon Mechanical Turk — now shut down

The course still teaches Mechanical Turk as a crowdsourcing marketplace for distributing simple human tasks (image labeling, data collection, business processing) to a distributed virtual workforce, at a price you set per task — and historically it was a genuine, widely-used part of the AWS AI ecosystem, feeding labeled training data into services like SageMaker Ground Truth and Amazon Augmented AI.

**This is now out of date in practice, not just theory:** Amazon announced the shutdown of Mechanical Turk in mid-2026, stopped accepting new customers around July 2026, and the service permanently closed on **September 30, 2026** — including removing Mechanical Turk as a workforce option inside both SageMaker Ground Truth and Amazon Augmented AI. As of this writing (December 2026), treat Mechanical Turk as **defunct** for any real production decision, even though it may still appear as a tested concept on the AIF-C01 exam for a while (exam content generally lags real-world service changes by months). If you need a crowdsourced labeling workforce today, the practical replacements are a vendor-managed workforce or your own private workforce inside SageMaker Ground Truth, or a dedicated third-party labeling vendor.

## Amazon Augmented AI (A2I) — human oversight of ML predictions

A2I adds human review into an otherwise automated ML pipeline, specifically for predictions where a model's confidence is low enough that an automatic decision is risky. The underlying model can be built anywhere — a SageMaker model, Rekognition, Textract, or a custom model entirely outside AWS — A2I only manages the review workflow layered on top.

The mechanics: an AI service or custom model makes a prediction → **high-confidence predictions return immediately** to the client application, with no human in the loop at all → **low-confidence predictions get routed for human review** instead → multiple reviewers' input gets consolidated using weighted scores → the final, human-reviewed result gets stored in S3, and can optionally be fed back into the training dataset to improve the underlying model over time.

Reviewers can be your own employees, a vendor workforce (some pre-screened specifically for confidentiality requirements, which matters for sensitive content), or — historically — Amazon Mechanical Turk. With Mechanical Turk gone as of September 2026, A2I review workflows now rely on a private workforce or a vendor-managed workforce instead; make sure any pre-2026 course material or diagram showing "Mechanical Turk" as an A2I reviewer option is read as a historical example, not a current configuration choice.

A concrete, recurring example from earlier in this module: Rekognition's content moderation (`03_vision_and_content_moderation.md`) uses exactly this pattern — confident moderation calls pass straight through, and only the uncertain 1–5% get routed to A2I for a human look, which is what makes large-scale content moderation operationally affordable in the first place.
