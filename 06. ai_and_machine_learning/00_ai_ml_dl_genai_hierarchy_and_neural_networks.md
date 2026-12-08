# AI, ML, Deep Learning & GenAI — The Hierarchy, and How Neural Networks Actually Work

## The nesting, and why it matters

These four terms get used almost interchangeably in casual conversation, but they're strictly nested inside one another, and knowing exactly where the boundary sits is worth more than it sounds for both the exam and real conversations with stakeholders who conflate "AI" with "ChatGPT":

```
Artificial Intelligence (AI)
  └─ Machine Learning (ML)
       └─ Deep Learning (DL)
            └─ Generative AI (Gen-AI)
```

**AI** is the broad umbrella: any system capable of tasks that normally require human intelligence — perception, reasoning, learning, problem-solving, decision-making. **ML** is one specific *approach* to building AI: instead of hand-coding rules, you feed a system data and let it learn the mapping itself. **Deep Learning** is one specific *technique* within ML, based on layered neural networks, suited to far more complex patterns than classic ML algorithms handle well. **Generative AI** is a further specialization within Deep Learning, specifically for *creating new* content rather than just classifying or predicting on existing data — this is covered in full in `00_genai_concepts_and_fundamentals.md` in the Bedrock module, since that's where it gets used for real.

The AI components behind any real system, regardless of where on this hierarchy it sits: a **Data Layer** (collecting the volume of data needed), an **ML Framework and Algorithm Layer** (where data scientists and engineers match the use case to a framework/algorithm), a **Model Layer** (the actual trained structure — parameters, functions, the optimizer), and an **Application Layer** (how the model's capabilities actually get served to users). It's a useful mental checklist when someone says "we're adding AI to the product" — which of these four layers are they actually touching?

### AI isn't the same thing as ML — a historical reminder

It's easy to assume "AI" always meant machine learning, but it didn't always. **MYCIN**, an expert system built in the 1970s to diagnose bacterial infections from reported symptoms and test results, is the classic counterexample: it ran on a collection of over 500 hand-written **rules** (plain yes/no and textual questions), with zero learning from data involved — it would rank likely culprit bacteria and even suggest a dosage, purely from rule logic. It was never actually used in production, partly because personal computers didn't exist yet to run it practically. The point for the exam and for real conversations alike: a rules-based expert system is still AI, even though it contains no ML whatsoever — "AI" and "ML" are not synonyms.

## What is Machine Learning?

ML is the specific branch of AI built around using data to improve a system's performance on a task, making predictions from data the model was trained on, **without explicit rule programming**. The two classic shapes this takes are **regression** (predicting a continuous number) and **classification** (predicting a category) — both covered in depth in the next file, since the course treats them as the entry point into supervised learning specifically.

## What is Deep Learning?

Deep Learning uses **neurons and synapses**, loosely modeled on the brain, to train a model capable of handling far more complex patterns than traditional ML algorithms can manage. It's called "deep" specifically because there's more than one layer of learning stacked on top of each other. Two defining practical traits: it needs a **large amount of input data** to work well, and it typically **requires a GPU** — the matrix math involved parallelizes far better on a GPU's architecture than a CPU's. Classic Deep Learning territory: Computer Vision (image classification, object detection, image segmentation) and Natural Language Processing (text classification, sentiment analysis, machine translation, language generation).

### Neural networks — the mechanics, at the level this exam actually needs

A neural network is built from small units called **nodes**, connected together and organized into **layers**: an **input layer**, one or more **hidden layers**, and an **output layer**. As the network sees large amounts of data, it adjusts the *strength* of the connections between nodes — nodes effectively "talk" to each other by passing data forward (or suppressing it) to the next layer, and over enough training examples this reshapes which signals get amplified and which get dampened. A real network can have billions of these nodes. The actual math behind weight updates (gradient descent, backpropagation) is covered from the training-mechanics side in the Bedrock module's ML Refresher (`03_bedrock_model_customization_and_fine_tuning.md`) — this file stays at the conceptual level the course itself targets.

**A worked intuition: recognizing handwritten digits.** Feed in a grid of pixels (input layer) → early hidden layers learn to detect simple patterns like lines and curves → later hidden layers combine those into digit-like shapes → the output layer produces a probability for each digit 0–9. Nobody explicitly programs "a vertical line probably means 1, 4, or 7" — the network *discovers* that pattern purely from seeing enough labeled examples. That's the core intuition worth holding onto for every deep learning use case: each layer learns a progressively more abstract pattern in the data, entirely from exposure to examples, not from hand-written rules.

## The Transformer architecture, briefly

The architecture behind essentially every modern LLM. Its defining advantage over older sequence models: it processes an entire sentence **as a whole**, instead of word by word, which makes training dramatically faster, and it uses a **self-attention** mechanism to give different words different relative importance within a sentence — which is exactly what makes transformer output read as more coherent than older models. "Transformer-based LLM" is the correct general term for Claude, GPT, Llama, and essentially everything in the Bedrock catalog; GPT itself stands for **Generative Pre-trained Transformer** (so "ChatGPT" literally spells out "Chat Generative Pre-trained Transformer"). Google's **BERT** (Bidirectional Encoder Representations from Transformers) is architecturally related but reads text in both directions at once rather than generating it left-to-right — which is why BERT excels at *understanding* tasks (classification, embeddings) while GPT-style models excel at *generation*. The diffusion-model architecture that powers image generation (Stable Diffusion, and the forward/reverse noising process) is covered in full in `00_genai_concepts_and_fundamentals.md`, since that's genuinely Bedrock/GenAI territory rather than general ML theory.

## Multi-modal models

A multi-modal model doesn't rely on a single type of input or output — it can take a mix of text, image, and audio in, and produce a mix of video, text, image, or audio out. GPT-4o is the course's own example. This matters practically when picking a model for a task: a model that's excellent at text but not genuinely multi-modal will either refuse image/audio input entirely or handle it noticeably worse than a model actually designed for mixed modalities from the ground up.

## "Humans are a mix of AI" — a useful framing for explaining this to non-technical stakeholders

A genuinely useful analogy the course uses to tie the whole hierarchy together: sometimes we reason with plain "if this happens, do that" logic (AI in the rules-based, MYCIN sense); sometimes we've seen enough similar examples that we classify something instantly without conscious rules (ML); sometimes we haven't seen the exact thing before but we've absorbed enough related concepts to make a judgment call anyway (Deep Learning); and sometimes we get creative and produce something genuinely new based on everything we've learned (Generative AI). It's a good one-liner for explaining to a non-technical audience why these four terms aren't just marketing synonyms for the same thing.

## ML terms you'll see referenced constantly (glossary)

These come up by name on the exam and in real vendor documentation, usually without being re-explained — worth having pinned down once, here, rather than looking them up every time they appear:

| Term | What it is |
|---|---|
| **GPT** (Generative Pre-trained Transformer) | Generates human text or code from input prompts |
| **BERT** (Bidirectional Encoder Representations from Transformers) | Similar intent to GPT, but reads text in both directions at once — strong at understanding/classification tasks |
| **RNN** (Recurrent Neural Network) | Built for sequential data — time-series, text — used in speech recognition and time-series prediction. Largely superseded by transformers for language, but still relevant for some time-series and lower-resource use cases |
| **ResNet** (Residual Network) | A deep convolutional neural network (CNN) architecture for image recognition, object detection, facial recognition |
| **SVM** (Support Vector Machine) | A classic ML algorithm for classification and regression, predating deep learning |
| **WaveNet** | Generates raw audio waveforms — used in speech synthesis |
| **GAN** (Generative Adversarial Network) | Two networks (a generator and a discriminator) trained against each other to produce synthetic images, video, or audio resembling real training data — useful for data augmentation. The diffusion-model approach covered in the Bedrock module has mostly overtaken GANs for image generation specifically, since diffusion trains more stably, but GANs are still a name you'll see on the exam |
| **XGBoost** (Extreme Gradient Boosting) | A fast, widely used implementation of gradient-boosted decision trees — a workhorse classical-ML algorithm, not deep learning, and one of the most commonly deployed real-world models for tabular data (fraud detection, churn prediction, ranking) because it's cheap to train and highly accurate on structured data |

Production reality worth flagging: a huge share of real-world tabular-data ML in production — fraud scoring, churn models, credit risk — still runs on XGBoost or similar gradient-boosted trees, not deep learning or LLMs. Deep learning wins decisively on unstructured data (images, audio, raw text), but for a spreadsheet-shaped problem, a well-tuned XGBoost model is often both cheaper and more accurate than reaching for a neural network.
