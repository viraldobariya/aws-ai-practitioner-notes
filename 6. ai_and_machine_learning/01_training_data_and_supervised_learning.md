# Training Data & Supervised Learning

## Why training data gets its own section

Training data is, by a wide margin, the single most critical stage in building a good model — **garbage in, garbage out** applies more brutally in ML than almost anywhere else in software, since a flawed dataset doesn't throw an error, it just quietly produces a confidently wrong model. Two independent dimensions describe any dataset, and both determine which algorithms are even usable on it.

### Labeled vs. unlabeled

**Labeled data** pairs each input with a known correct output — a dataset of animal images where every image is tagged `cat` or `dog`. This is what **Supervised Learning** requires: the model learns to map inputs to known outputs. **Unlabeled data** has only the inputs, with no answer key at all — the same images, with no tags. This is the territory of **Unsupervised Learning** (covered in the next file), where the model has to find structure on its own.

### Structured vs. unstructured

**Structured data** is organized into rows and columns, like a spreadsheet — **tabular data** (a customer table with `name`, `age`, `purchase_amount` columns) or **time series data** (stock prices recorded daily). **Unstructured data** doesn't follow a fixed schema and is usually text-heavy or multimedia — product review text, social media posts, raw images. Which bucket your data falls into drives the feature engineering approach (see below) and, often, the whole choice of algorithm family.

## Supervised Learning

Supervised learning learns a mapping function that can predict the output for new, unseen input, using labeled data. It's very powerful, but genuinely difficult to pull off well at the scale of millions of labeled datapoints, simply because labeling at that volume is expensive. It splits into two shapes:

### Regression — predicting a number

The output is **continuous** — it can take any value within a range. Classic examples: predicting house prices from size/location/bedroom count, forecasting a stock price from historical data, predicting tomorrow's temperature from historical weather data. The simplest case, linear regression, fits a line through the data — "given a person is 1.6m tall, the line predicts ~60kg" — and the same idea generalizes to much more complex, non-linear relationships with more sophisticated algorithms.

### Classification — predicting a category

The output is **discrete** — it falls into one of a fixed set of categories, rather than a number. Three shapes, from simplest to most general:
- **Binary classification** — exactly two classes, e.g. spam vs. not-spam.
- **Multiclass classification** — more than two mutually exclusive classes, e.g. mammal / bird / reptile.
- **Multi-label classification** — more than one label can apply at once to the same input, e.g. a movie tagged both "action" and "comedy."

The course names **K-nearest neighbors (k-NN)** as its key example algorithm — it classifies a new point by looking at the labels of the `k` closest training points to it. Worth knowing that in real production classification work, k-NN is rarely the first choice at scale (it's slow to query as the dataset grows, since it has to compare against every stored point); **logistic regression**, **decision trees/random forests**, **SVMs**, and **gradient-boosted trees (XGBoost)** are far more commonly deployed for tabular classification, while deep neural networks dominate for image/text classification. k-NN is genuinely useful to know conceptually (it's the simplest possible classifier to reason about), but don't assume it's what's actually running behind a real classification feature.

Classification use cases worth having ready: fraud detection, image classification, customer retention / churn prediction, medical diagnostics support.

## Training, validation, and test sets

Every supervised learning project splits its labeled data three ways, and mixing these up is a classic rookie mistake worth guarding against deliberately:

| Split | Purpose | Typical share |
|---|---|---|
| **Training set** | Used to actually train the model — this is where the weights get learned | 60–80% |
| **Validation set** | Used to tune hyperparameters and check performance *during* development — never used to update weights directly | 10–20% |
| **Test set** | Used exactly once, at the very end, to report the final, honest performance number | 10–20% |

The reason the test set is held back and never touched during tuning: if you repeatedly check performance on the same set you're also tuning against, you'll unconsciously overfit your hyperparameter choices to that specific set, and the reported number stops being a fair estimate of how the model performs on genuinely new data. The test set is the one number you can trust precisely because nothing about the model or its hyperparameters was ever adjusted in response to it.

## Feature engineering

Feature engineering is using domain knowledge to turn raw data into the inputs a model can actually learn from well — and it's the step that most directly determines whether a supervised model performs well, especially on structured data. Three sub-techniques:

- **Feature extraction** — deriving a new, more useful field from raw data (turning a `birth_date` column into an `age` column).
- **Feature selection** — keeping only the genuinely predictive columns, dropping the noise (location and bedroom count matter for house price; the owner's favorite color almost certainly doesn't).
- **Feature transformation** — reshaping a feature for better model behavior, most commonly **normalizing** numeric features onto a similar scale, which helps gradient-descent-based training converge faster since no single feature's raw scale dominates the loss landscape.

**On structured/tabular data**, feature engineering typically looks like: creating a derived ratio (`price per square foot` from `price` and `size`), selecting the handful of genuinely predictive columns, and normalizing numeric columns onto comparable scales.

**On unstructured data**, it looks completely different, because there's no existing column structure to work with at all: for **text**, converting words into numerical features via **TF-IDF** (a classic statistical weighting scheme) or **word embeddings** (the dense-vector approach covered in full in the Bedrock module's embeddings section); for **images**, extracting features like edges and textures, historically done by hand but now almost always learned automatically by a **CNN** (convolutional neural network) as part of training rather than engineered manually in advance.

Feature engineering matters most for **Supervised Learning** specifically — unsupervised techniques can still benefit from it, but supervised models live or die by the quality of the features they're given, since there's a specific correct answer being predicted that a bad feature set can make genuinely unlearnable.
