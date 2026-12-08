# What Is AI, and How Does It Actually Work?

## Artificial Intelligence, as a field

Artificial Intelligence is the branch of computer science dedicated to solving problems we normally associate with human intelligence — recognizing an image, understanding spoken language, making a judgment call, learning from experience. It's deliberately a broad, outcome-based definition rather than a specific technique: anything that convincingly does one of those "human" tasks counts as AI, whether it's a simple rule-based system from the 1970s or a modern billion-parameter model.

## How AI actually "works," mechanically

Strip away the hype and the core loop is simple: a **data scientist** collects a **training dataset** (labeled examples — thousands of photos tagged "apple," "banana," "peaches"), runs it through a **classification algorithm** to **train a model**, and the output is an **AI model** that can now look at new, unlabeled input — a photo it's never seen — and answer "what is this?" correctly, because it learned the underlying pattern from the training data rather than being told the answer directly.

```
Training Dataset (labeled: apples, bananas, peaches)
        ↓ [Data Scientist runs a Classification Algorithm]
   Train Model
        ↓
    AI Model
        ↓ [User shows a new, unlabeled photo: "What is this?"]
   "Apple"
```

This same shape — collect data, train a model, use the model to generalize to new input — underlies essentially everything covered later in this project, from a simple classifier to a trillion-parameter foundation model. What changes across that range is the *scale* of data and compute involved, and the *sophistication* of the algorithm, not the fundamental loop.

## A brief history, because the exam likes dates

AI isn't new — it's just had several distinct waves of hype and progress, each one worth knowing roughly when it happened:

- **1950s — Birth of AI.** Alan Turing proposes the Turing Test (can a human tell they're talking to a machine?); John McCarthy coins the term "Artificial Intelligence" itself.
- **1970s — Expert Systems.** Rule-based systems encode human expert knowledge as explicit if-then rules — MYCIN, for example, used this approach to help diagnose bacterial infections.
- **1997 — Deep Blue.** IBM's Deep Blue defeats world chess champion Garry Kasparov — the first time a machine beat a human champion at a complex strategy game under tournament conditions.
- **1990s — Machine Learning & Data Mining.** The field shifts from hand-coded rules toward algorithms that *learn* patterns directly from data.
- **2010s — Deep Learning Revolution.** Google's AlphaGo defeats Go champion Lee Sedol in 2016 — a milestone, since Go has vastly more possible positions than chess, making pure brute-force search impractical; deep neural networks make this kind of pattern-learning-at-scale possible.
- **2020s — AI in Everyday Life.** Virtual assistants, autonomous vehicles, healthcare diagnostics, and — most relevant to this whole notes project — generative AI going mainstream, alongside growing public discussion of AI ethics and regulation.

## AI, Machine Learning, Deep Learning, and Generative AI — how they nest

These four terms get used almost interchangeably in casual conversation, but they're actually nested inside each other, each one a more specific subset of the one before it:

```
Artificial Intelligence   (the whole field — any technique that mimics human-like capability)
   └─ Machine Learning     (a specific approach: learn patterns from data rather than hand-coded rules)
       └─ Deep Learning    (ML using layered neural networks, good at unstructured data — images, audio, text)
           └─ Generative AI (deep learning models that create new content, rather than just classify/predict)
```

When most people casually say "AI" today — meaning ChatGPT, DALL·E, and similar tools — they're really talking about the innermost box, Generative AI. It's worth holding onto the distinction: every generative AI system is deep learning, every deep learning system is machine learning, but plenty of real-world AI (a simple fraud-detection rule engine, a basic recommendation algorithm) is **not** deep learning or generative at all. A full treatment of *how* machine learning models actually learn — supervised vs. unsupervised vs. reinforcement learning, training/validation splits, the different model types — lives in `06. ai_and_machine_learning/`, since that's a big enough topic to deserve its own module; this file only needs you to know where generative AI sits in the bigger picture before diving into Bedrock and GenAI specifically.

## Real-world AI use cases

Spread across a genuinely wide range of domains, which is itself worth remembering for the exam's "where is AI actually used" style questions: transcribing and translating spoken language; playing (and beating) humans at complex games like chess, Go, and StarCraft; self-driving cars and autonomous flight; speech recognition and generation; suggesting code to developers (the category Bedrock/Amazon Q-style tools fall into); medical diagnosis; automating business processes; and fraud detection.

### A concrete example: Intelligent Document Processing (IDP)

A genuinely common production pattern worth understanding end to end: you feed in a scanned invoice (an image inside a PDF) — seller name, buyer name, a line-item table of items, prices, and quantities, all as pixels, not structured data. An IDP pipeline runs **Computer Vision** (to locate where the text and table regions actually are on the page), **Deep Learning** (to read the characters and structure), and **Natural Language Processing** (to understand field labels like "Seller:" or "Qty") together, and the end result is that same invoice landing as clean, structured rows in a database — seller, buyer, and a parsed item/price/quantity table — with zero manual data entry. This exact pattern is what Amazon Textract does as a managed service, covered in `07. aws_managed_ai_services/`, and it's a genuinely useful mental model for *why* AI services get layered the way AWS layers them: CV + DL + NLP, combined, solving one concrete business problem.
