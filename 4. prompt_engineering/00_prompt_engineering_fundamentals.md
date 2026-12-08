# Prompt Engineering Fundamentals

## What prompt engineering actually is

A naive prompt — `"Summarize what is AWS"` — gives a model very little to work with and leaves almost everything to its own interpretation: how long should the summary be, for whom, in what tone, focused on what. Prompt engineering is the practice of deliberately designing, structuring, and refining a prompt so the model's output reliably matches what you actually need, rather than hoping a vague instruction happens to land well.

It's worth being clear about why this works at all: an LLM generates text by repeatedly predicting the most likely next token given everything that came before it (the full mechanics — including exactly why this makes output non-deterministic — are covered in `00_genai_concepts_and_fundamentals.md` in the Bedrock module). A better-engineered prompt doesn't change how the model generates text; it changes the probability distribution the model is sampling from at every step, by giving it more to condition on. More context, clearer instructions, and an explicit output format all narrow that distribution toward the response you actually want.

## The four components of a well-structured prompt

A prompt that leaves little to chance is usually built from four distinct pieces:

- **Instructions** — the task itself: what you want the model to do, and how it should go about doing it.
- **Context** — background information that frames the task (who the audience is, what the broader situation is).
- **Input data** — the actual content the model needs to act on.
- **Output indicator** — the format, length, or structure you expect the response to take.

A naive prompt usually only has the first piece, implicitly, and nothing else. Making all four explicit is most of what "prompt engineering" means in practice. A concrete before/after:

**Naive:** `"Summarize what is AWS"`

**Structured**, with each component labeled:
```
Instructions: Write a concise summary that captures the main points of an article about
  learning AWS. Focus on key services relevant to beginners, and include learning
  resources and career benefits.
Context: I am teaching a beginner's course on AWS.
Input data: [the article text itself]
Output indicator: Provide a 2-3 sentence summary.
```

The structured version reliably produces a focused, appropriately-scoped summary; the naive version might just as easily produce a technical deep-dive, a bullet list, or a three-paragraph essay — all "valid" summaries of the same input, but not necessarily the one you wanted.

A second worked example, from a real travel-planning prompt, shows the same four components applied to a completely different task:

```
Instructions: Generate a detailed 3-day travel itinerary for a trip to Paris, France.
  Include historical landmarks, art museums, and popular local restaurants, balancing
  guided tours with free time. Each day should suggest breakfast, lunch, and dinner.
Context: The traveler has never been to Paris before, is interested in history, art,
  and authentic French cuisine, is comfortable with public transport, and enjoys
  walking tours.
Input data: 3-day trip to Paris
Output indicator: A day-by-day itinerary with specific times, locations, descriptions,
  and dining recommendations.
```

Compare that to the naive version of the same request — `"Create a travel itinerary"` — and the gap in usefulness is obvious before the model even generates anything.

## Negative prompting

Negative prompting is explicitly telling the model what **not** to include or do, rather than only stating what you want. It serves three concrete purposes: **avoiding unwanted content** (reducing the chance of irrelevant or inappropriate material slipping in), **maintaining focus** (keeping the model from wandering into tangents), and **enhancing clarity** (stopping it from reaching for overly technical language or excessive detail when a simple answer is what's needed).

Applied to the Paris itinerary example above, a negative-prompting clause added at the end makes a real difference: `"Do not include activities that are primarily for children or families, avoid overly touristy restaurants, and exclude any activities requiring extensive travel outside Paris city center (except for Versailles)."` Without it, a model has no particular reason to avoid the most touristy, generic restaurant recommendations it's seen most often in training data — the negative constraint actively steers it away from the "average" answer toward the specific one you want.

It's worth being precise about what negative prompting is *not*: it's a content-and-scope-shaping technique applied inside a single prompt, not a safety or abuse-prevention mechanism. Blocking genuinely harmful categories of content is the job of **Guardrails** (covered in the Bedrock module, `05_bedrock_guardrails_agents_and_monitoring.md`), which enforce a policy independently of whatever any individual prompt says. Negative prompting shapes a good-faith response; Guardrails defend against a bad-faith one.

## Prompt performance: the settings that shape output

Several settings sit alongside the prompt text itself and change how the model turns its predictions into the final response:

- **System prompt** — standing instructions for how the model should behave and reply throughout the interaction, set once rather than repeated in every message.
- **Temperature (0–1)** — controls randomness in next-token sampling. Low (e.g. 0.2) keeps output conservative, repetitive, and focused on the single most likely response; high (e.g. 1.0) makes it more diverse and creative, at some cost to coherence.
- **Top P (0–1)** — restricts sampling to the smallest set of tokens whose combined probability reaches P. A low P (e.g. 0.25) considers only the most likely ~25% of probability mass, giving a more coherent response; a high P (e.g. 0.99) opens up a much broader range of possible words.
- **Top K** — caps the number of candidate next-tokens outright. A low K (e.g. 10) keeps the response focused on highly probable words; a high K (e.g. 500) allows far more variety.
- **Length / max tokens** — the ceiling on how long the response can run.
- **Stop sequences** — specific strings that, once generated, immediately halt further output.

This is the same parameter set covered in full depth — including the exact mechanics of nucleus sampling and the full general-LLM-parameters table — in the Bedrock module's `01_bedrock_overview_and_model_playground.md`; nothing here contradicts that, this is just the prompting-specific angle on the same settings. A quick real-world illustration of temperature/Top-P/Top-K at the extremes, from an actual side-by-side test writing a short story about a robot learning to cook: at low temperature/Top-P/Top-K, the story came out tight and literal — one scene, one chef, one dish, a clean beginning-middle-end. At high temperature/Top-P/Top-K, the story sprawled into a full classroom of robots, multiple named characters, and an unplanned subplot (another robot stepping in to help) — more imaginative, but also less predictable and harder to constrain to a specific length or structure. That's the practical trade-off in one sentence: low settings for anything that needs to be consistent and parseable, high settings for anything where variety and surprise are the actual goal.

## Prompt latency

Latency — how fast the model responds — is driven by a different set of factors entirely: the **model's size**, the **model family itself** (Llama and Claude don't perform identically even at a similar scale), the **number of input tokens** (more input, slower), and the **number of output tokens** (more output, slower). Critically, **latency is not affected by temperature, Top P, or Top K** — those settings change *what* gets generated, not *how fast* generation happens. This mirrors a point made in the Bedrock pricing notes about cost: temperature/Top-P/Top-K are "free" dials in both senses — no effect on price, no effect on speed.

In production terms: if a feature feels slow, the fix is picking a smaller/faster model, trimming the input context, or capping max output tokens — not touching the sampling parameters, which won't move the needle on latency at all.
