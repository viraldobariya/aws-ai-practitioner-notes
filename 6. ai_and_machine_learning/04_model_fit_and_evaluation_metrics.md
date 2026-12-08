# Model Fit & Evaluation Metrics

## Overfitting, underfitting, and balanced fit

When a model performs poorly, the first diagnostic question is always: what's its *fit* like?

- **Overfitting** — performs well on training data, but poorly on evaluation/unseen data. The model has effectively memorized the training set, including its noise, rather than learning the underlying pattern.
- **Underfitting** — performs poorly even on the training data itself. Usually means the model is too simple for the problem, or the features it's given are too weak to capture the real pattern.
- **Balanced** — neither of the above; the model generalizes well to new data.

### Why this happens: bias and variance

Bias and variance are the two underlying forces that drive overfitting and underfitting, and understanding them properly is what tells you *which* fix actually applies.

**Bias** is the error between a model's predictions and the true values, caused by the model being structurally too simple for the real relationship in the data — e.g. fitting a straight line to data that's genuinely curved. **High bias = underfitting.** To reduce bias: use a more complex model, or add more/better features.

**Variance** is how much a model's performance swings if you retrain it on a different sample drawn from the same underlying distribution. A model with high variance is overly sensitive to the specific training data it happened to see — this is exactly what overfitting looks like: great on the training set, poor on anything slightly different. **High variance = overfitting.** To reduce variance: do feature selection (fewer, more genuinely important features), or evaluate across multiple different train/test splits rather than trusting a single split.

```
             Low Variance        High Variance
High Bias     Underfitting        (rare combination,
                                    still bad on both counts)
Low Bias      Balanced            Overfitting
```

The practical exam/production framing: underfitting and high bias are the same diagnosis viewed two ways, and so are overfitting and high variance — if someone says "the model has high variance," that's just a more precise way of saying "it's overfitting."

## Classification metrics: the confusion matrix

The confusion matrix is the foundation almost every classification metric is built from. For a binary classifier (say, spam vs. not-spam):

| | Predicted Positive (spam) | Predicted Negative (not spam) |
|---|---|---|
| **Actual Positive** | True Positive (TP) | False Negative (FN) |
| **Actual Negative** | False Positive (FP) | True Negative (TN) |

From these four counts, every standard classification metric falls out directly:

```
Precision = TP / (TP + FP)      — of everything flagged positive, how much was actually positive?
Recall    = TP / (TP + FN)      — of everything actually positive, how much did we catch?
F1 Score  = 2 × Precision × Recall / (Precision + Recall)
Accuracy  = (TP + TN) / (TP + TN + FP + FN)
```

**Choosing the right one for the situation is the actual exam/production skill here**, not memorizing the formulas:
- **Precision** matters most when false positives are expensive — e.g. flagging a legitimate transaction as fraud and blocking a real customer.
- **Recall** matters most when false negatives are expensive — e.g. missing an actual fraudulent transaction, or missing an actual disease case in a diagnostic screen.
- **F1** is the right call when you want a single balanced number, especially on an **imbalanced dataset** (99% not-spam, 1% spam) where accuracy alone would be dangerously misleading.
- **Accuracy** is genuinely only trustworthy on a roughly **balanced** dataset. On a 99%-not-spam dataset, a model that just predicts "not spam" every single time scores 99% accuracy while being completely useless — this is the single most common real-world misuse of a metric, and worth internalizing as a reflex check before ever quoting an accuracy number on skewed data.

The confusion matrix generalizes cleanly beyond binary — a 3×3 (or N×N) version works the same way for multi-class problems (negative/neutral/positive sentiment, for instance), just with the per-class precision/recall computed one row/column at a time instead of a single 2×2 grid.

### AUC-ROC

AUC-ROC (Area Under the Curve — Receiver Operating Characteristic) answers a different question: not "how good is the model at one fixed threshold," but "how good is the model across *every possible* threshold at once." The ROC curve plots the true positive rate (recall/sensitivity) against the false positive rate (1 − specificity) as the classification threshold is swept from 0 to 1, and the **AUC** is the area under that curve — a single number from 0 to 1, where 1.0 is a perfect classifier and 0.5 is no better than a coin flip. It's the right tool specifically for **comparing two or more models to each other**, or for deciding where to actually set your decision threshold for a given business cost trade-off, rather than for judging one fixed-threshold model in isolation.

## Regression metrics

Classification metrics don't apply at all to regression — there's no "true positive" when the output is a continuous number. Four metrics cover this case instead:

```
MAE  (Mean Absolute Error)            = (1/n) × Σ|yᵢ − ŷᵢ|
MAPE (Mean Absolute Percentage Error) = (1/n) × Σ|(yᵢ − ŷᵢ) / yᵢ|
RMSE (Root Mean Squared Error)        = √[(1/n) × Σ(ŷᵢ − yᵢ)²]
R² (R-Squared)                        — proportion of variance explained
```

**MAE, MAPE, and RMSE all measure *error* — how far off the predictions are, on average**, just in slightly different units: MAE is in the original units (an RMSE of 5 on test scores means predictions are off by about 5 points on average), MAPE expresses that same error as a percentage (useful when comparing error across differently-scaled quantities), and RMSE specifically penalizes large errors more heavily than small ones, since the errors get squared before averaging. **R² measures something different: *variance explained*, not raw error** — an R² of 0.8 on a "predict test scores from hours studied" model means 80% of the variation in test scores is explained by hours studied, with the remaining 20% coming from other factors (natural ability, luck, sleep) the model doesn't see at all. R² close to 1 means the model's predictions track the real variation well; it says nothing by itself about the absolute size of the errors, which is exactly why it's normally reported alongside RMSE or MAE, not instead of them.

One more cross-reference worth making explicit: the text-generation metrics ROUGE, BLEU, BERTScore, and Perplexity are a *different* evaluation family entirely, specific to generative/LLM output rather than classic regression or classification — those live in full, with worked examples, in the Bedrock module's `06_bedrock_model_evaluation.md`, since that's where they actually get used in practice.
