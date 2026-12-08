# The ML Project Lifecycle, Hyperparameter Tuning & Inferencing

## Phases of a machine learning project

A real ML project runs through a fairly consistent lifecycle, and it's worth knowing the full loop — not just the "training" step most people picture when they hear "machine learning":

```
Business Problem
   → ML Problem Framing
     → Data Collection & Preparation  ⇄  Data Augmentation
       → Feature Engineering  ⇄  Feature Augmentation
         → Model Training & Parameter Tuning
           → Model Evaluation  → (goals not met → back to Data Collection, add new data, retrain)
             → Model Testing & Deployment
               → Monitoring & Debugging → Predictions
```

**Define business goals.** Stakeholders define the value, budget, and success criteria up front — and defining the right **KPIs** here is genuinely critical, since everything downstream gets judged against them. A project with vague success criteria tends to produce a technically fine model that nobody agrees is actually "done."

**ML problem framing.** Convert the business problem into an actual ML problem, and — just as importantly — determine whether ML is even the right tool at all (see the closing section below). This step typically involves data scientists, data engineers, ML architects, and the business's own subject-matter experts working together, since framing the problem wrong here propagates through every later stage.

**Data processing.** Get the data into a usable, centrally accessible format (collection and integration), make it understandable through preprocessing and visualization, and run feature engineering to create, transform, and extract the variables the model will actually train on.

**Model development.** Training, tuning, and evaluation — an inherently iterative loop, not a single pass. Expect to come back and do more feature engineering, and retune hyperparameters, multiple times before the model is actually good enough.

**Exploratory Data Analysis (EDA).** Before or alongside model development, visualize the data with graphs and check a **correlation matrix** — how strongly pairs of variables move together — to decide which features are likely to matter. A feature strongly correlated with the target (e.g. hours studied vs. test score) is a strong candidate to keep; a feature with near-zero correlation to everything is a candidate to drop.

**Retrain.** If evaluation shows the model isn't meeting business goals, go back: improve the data and features, adjust hyperparameters, and run again. This loop (data → train → evaluate → not good enough → back to data) is normal, not a failure state.

**Deployment.** Once results are good, pick a deployment mode — real-time, serverless, asynchronous, batch, or on-premises — matched to how the predictions actually get consumed (see Inferencing below).

**Monitoring.** Deploy systems to continuously check the model is still performing at the expected level, catch problems early, and debug/understand behavior when something drifts. A model that was accurate at launch can silently degrade over months as the real-world data distribution shifts away from what it was trained on — this is **model drift**, and it's exactly why monitoring is its own permanent phase, not a one-time check.

**Iteration.** The model keeps getting refined as new data arrives and requirements change. Treat the whole lifecycle as a loop, not a line — iteration is what keeps a model accurate and relevant over time, rather than slowly going stale.

## Hyperparameter tuning

A **hyperparameter** is a setting that defines the model's structure and the training process itself, chosen *before* training begins — learning rate, batch size, number of epochs, and regularization strength are the four the course calls out by name (the deeper math behind learning rate/batch size/epochs — including the exact formulas and a worked numeric example — lives in the Bedrock module's ML Refresher, `03_bedrock_model_customization_and_fine_tuning.md`, since that's where you'll actually be setting them for a real fine-tuning job).

**Hyperparameter tuning** is the search for the combination of these settings that gives the best model performance — done well, it improves accuracy, reduces overfitting, and improves generalization to new data. Two classic search strategies: **grid search** (exhaustively try every combination on a predefined grid of values — thorough but expensive) and **random search** (sample combinations randomly — often finds a near-optimal combination far faster than exhaustive grid search, especially when only a few hyperparameters actually matter much). In practice on AWS, this search is usually automated rather than run by hand — **SageMaker Automatic Model Tuning (AMT)** runs exactly this kind of search for you, and gets a full treatment in the SageMaker module (`08. amazon_sagemaker/`).

**Regularization** is the knob that directly trades off model simplicity against complexity — turning it up pulls the model toward simpler behavior, specifically to reduce overfitting, at some cost to how tightly it can fit the training data.

### What to actually do about overfitting

Overfitting shows up as good training performance but poor performance on new data, and it has a few distinct root causes, each with its own fix:

| Cause | Fix |
|---|---|
| Training data too small / unrepresentative | Collect more data |
| Trained too long on the same sample | Early stopping |
| Low diversity in the training set | Data augmentation |
| Model too complex, fitting noise | Adjust hyperparameters (increase regularization) — note you can't literally "add" new hyperparameters, only tune the ones the model already has |
| Any of the above, as a general hedge | **Ensembling** — combine multiple models to get a more robust, averaged result |

## Inferencing: making predictions on new data

Once trained, a model's actual use in production is called **inferencing**, and it comes in two very different shapes, picked based on what the use case actually needs:

| | Real-time | Batch |
|---|---|---|
| **Speed requirement** | Immediate response needed as data arrives | No urgency — can run on a schedule |
| **Trade-off favored** | Speed over perfect accuracy | Accuracy/thoroughness over speed |
| **Typical example** | A chatbot responding to a live user message | Large bulk dataset analyzed all at once, overnight |
| **Delivery shape** | Synchronous — user sends prompt, gets immediate response | Asynchronous — results land somewhere (e.g. S3) once the whole job finishes |

This exact distinction is also why Bedrock offers both an on-demand/streaming path and a separate **Batch inference** mode (`02_bedrock_throughput_pricing_and_inference_profiles.md`) — it's the same real-time-vs-batch trade-off, just applied specifically to LLM inference.

### Inferencing at the edge

**Edge devices** — a Raspberry Pi is the course's own example — sit physically close to where data is generated, often in locations with limited or unreliable internet connectivity, and generally have far less compute power than a data-center server. This creates a genuine architectural choice:

- **A Small Language Model (SLM) running directly on the edge device** — very low latency, a small compute footprint, and full offline capability, since there's no network round-trip at all.
- **A Large Language Model (LLM) running on a remote server, called via API** — far more capable, but at the cost of higher latency, and it simply won't work at all if the device loses its internet connection.

The practical decision: edge/SLM deployment fits latency-critical or connectivity-unreliable scenarios (industrial sensors, in-vehicle systems, remote field equipment); remote/LLM deployment fits everything where raw capability matters more than latency and a stable connection can be assumed.

## When machine learning is *not* appropriate

A genuinely important exam point, and a useful real-world instinct too: for a **deterministic problem** — one with a solution that can simply be computed exactly — plain code that solves the problem directly is the better tool, not ML. The course's own example: *"a deck contains five red cards, three blue cards, and two yellow cards — what's the probability of drawing a blue card?"* This has an exact answer (3/10) computable with a one-line formula. Running this through Supervised Learning, Unsupervised Learning, or Reinforcement Learning would only ever produce an *approximation* of a number you could compute exactly — and even today's LLMs with built-in reasoning capability aren't perfect at this kind of deterministic calculation, making them, if anything, a *worse* tool for a problem that already has a clean, closed-form answer. The practical litmus test worth applying before reaching for ML on any new problem: **if you can write down the exact formula or rule that solves it, write the formula — don't train a model to approximate something you already know exactly.**
