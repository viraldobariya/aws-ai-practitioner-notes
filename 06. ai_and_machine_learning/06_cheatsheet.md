# AI & Machine Learning — Exam Cheat Sheet

One-page recap of this module, in the same style as the Bedrock module's cheat sheet. Read the other files for full explanations — this is the cram sheet.

## The hierarchy

```
AI ⊃ ML ⊃ Deep Learning ⊃ Generative AI
```
AI = any system doing human-like tasks (rules-based counts too — see MYCIN). ML = learns from data instead of hand-coded rules. Deep Learning = neural networks, needs lots of data + GPUs. Gen-AI = Deep Learning specialized for *creating new* content.

## Learning types — which one, and why

| Type | Needs | Goal | Classic algorithm/example |
|---|---|---|---|
| Supervised — Regression | Labeled, continuous target | Predict a number | Linear regression |
| Supervised — Classification | Labeled, categorical target | Predict a category | k-NN (also: logistic regression, decision trees, XGBoost) |
| Unsupervised — Clustering | Unlabeled | Group similar points | K-means |
| Unsupervised — Association rules | Unlabeled (transactions) | Find co-occurring items | Apriori |
| Unsupervised — Anomaly detection | Unlabeled | Flag outliers | Isolation Forest |
| Semi-supervised | A little labeled + lots unlabeled | Bootstrap labels (pseudo-labeling) | — |
| Self-supervised | Unlabeled, model makes its own labels | Learn representations via pretext tasks | How BERT/GPT get pretrained |
| Reinforcement Learning | No dataset — agent + environment + reward | Maximize cumulative reward | Agent/Environment/Action/Reward/State/Policy |
| RLHF | Human preference comparisons | Align model output to human judgment | SFT → reward model → RL optimization (PPO) |

## Glossary — exam-favorite acronyms

GPT (generate text/code) · BERT (bidirectional, understanding-focused) · RNN (sequential data) · ResNet (CNN for images) · SVM (classic classification/regression) · WaveNet (raw audio generation) · GAN (generator vs. discriminator, synthetic data) · XGBoost (gradient-boosted trees, tabular-data workhorse).

## Bias vs. variance — the 2×2 to memorize

```
High Bias  + Low Variance  = Underfitting   (model too simple)
Low Bias   + High Variance = Overfitting    (model too sensitive to training data)
Low Bias   + Low Variance  = Balanced       (the goal)
```
Fix high bias → more complex model, more features. Fix high variance → feature selection, more/varied data, regularization, ensembling.

## Classification metrics — pick by what's expensive to get wrong

```
Precision = TP / (TP + FP)   → use when false positives are costly
Recall    = TP / (TP + FN)   → use when false negatives are costly
F1        = 2PR / (P + R)    → balance, especially on imbalanced data
Accuracy  = (TP+TN) / all    → only trustworthy on balanced data
AUC-ROC                       → compares models/thresholds across the whole range, not one fixed point
```

## Regression metrics

```
MAE, MAPE, RMSE → measure ERROR (how far off, on average)
R²              → measures VARIANCE EXPLAINED (not error) — closer to 1 = better
```

## ML project lifecycle, in one line each

Business problem → ML problem framing → data collection/prep → feature engineering → train & tune → evaluate (goals not met → loop back, add data, retrain) → test & deploy → monitor & debug (watch for model drift) → iterate.

## Hyperparameters vs. inference settings vs. learned parameters

Already covered in depth in the Bedrock module — don't re-derive it, just recall the three-way split: **learned parameters** (weights/biases, what the model *is*) vs. **hyperparameters** (learning rate, batch size, epochs, regularization — chosen before training) vs. **inference-time decoding settings** (temperature, Top P, Top K — chosen per API call). Full breakdown: `03. amazon_bedrock_and_genai/03_bedrock_model_customization_and_fine_tuning.md` and `01_bedrock_overview_and_model_playground.md`.

## Inferencing

Real-time (speed over accuracy, e.g. chatbots) vs. Batch (accuracy/thoroughness over speed, async, e.g. S3-in/S3-out bulk jobs). Edge: SLM on-device (low latency, offline-capable) vs. LLM on a remote server (more capable, needs connectivity, higher latency).

## When NOT to use ML

Deterministic, exactly-computable problems (a probability calculation, a closed-form formula) — write the formula, don't train a model to approximate something you already know exactly. Even reasoning-capable LLMs are not a good fit here.

## Where this module hands off to others

- Diffusion models, tokenization, embeddings, transformer deep dive specifics for GenAI → `03. amazon_bedrock_and_genai/00_genai_concepts_and_fundamentals.md`
- ROUGE/BLEU/BERTScore/Perplexity, LLM-as-judge, business metrics → `03. amazon_bedrock_and_genai/06_bedrock_model_evaluation.md`
- SFT/CPT/Distillation/RFT, epochs/batch/learning rate math, parameters vs. hyperparameters → `03. amazon_bedrock_and_genai/03_bedrock_model_customization_and_fine_tuning.md`
- SageMaker Automatic Model Tuning (the managed version of hyperparameter search) → `08. amazon_sagemaker/`

## Files in this module

1. `00_ai_ml_dl_genai_hierarchy_and_neural_networks.md` — the AI/ML/DL/GenAI nesting, AI components, neural networks, transformers, multi-modal models, ML term glossary
2. `01_training_data_and_supervised_learning.md` — labeled/unlabeled, structured/unstructured, regression, classification, train/val/test splits, feature engineering
3. `02_unsupervised_semi_and_self_supervised_learning.md` — clustering, association rules, anomaly detection, semi- and self-supervised learning
4. `03_reinforcement_learning_and_rlhf.md` — RL fundamentals, maze example, RLHF end to end
5. `04_model_fit_and_evaluation_metrics.md` — overfitting/underfitting, bias/variance, confusion matrix, AUC-ROC, regression metrics
6. `05_ml_project_lifecycle_hyperparameters_and_inferencing.md` — full ML lifecycle, hyperparameter tuning, overfitting fixes, real-time vs. batch inferencing, edge inferencing, when ML isn't appropriate
7. `06_cheatsheet.md` — this file
