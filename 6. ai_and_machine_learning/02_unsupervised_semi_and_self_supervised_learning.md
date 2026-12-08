# Unsupervised, Semi-Supervised & Self-Supervised Learning

## Unsupervised Learning

Where supervised learning needs a labeled answer key, unsupervised learning works purely from unlabeled data — the goal is to discover inherent patterns, structures, or relationships the data already contains, without being told in advance what to look for. A subtlety worth getting right: the *machine* finds and creates the groups on its own, but a human still typically goes back afterward and puts a meaningful label on each discovered group ("these are our bargain-hunters," "these are our loyal high-spenders") — the algorithm itself has no concept of what the groups "mean." Feature engineering still helps improve the quality of this kind of training, even without labels to predict.

Three common techniques, each solving a genuinely different kind of question:

### Clustering

Groups similar data points together based on their features. The textbook example: an e-commerce company wants to segment customers by purchasing behavior (frequency, average order value) to understand distinct groups without pre-defining what those groups should be — the classic algorithm here is **K-means clustering**, and the outcome is a set of customer segments the marketing team can then target with tailored strategies. Other real use cases: recommender systems, and general customer segmentation beyond just e-commerce.

### Association rule learning

Finds items that frequently co-occur. The textbook example is **market basket analysis** — a supermarket wants to know which products get bought together (bread and butter, for instance), using the **Apriori algorithm** on transaction records, so it can place associated products near each other to boost sales. This is the technique behind "customers who bought this also bought…" style recommendations, though modern large-scale recommender systems have mostly moved on to more sophisticated collaborative-filtering and embedding-based approaches for anything beyond simple co-purchase rules.

### Anomaly detection

Finds data points that deviate significantly from typical behavior. The textbook example: detecting fraudulent credit card transactions from amount, location, and time data, using an algorithm like **Isolation Forest**, flagging outliers for further investigation. This same pattern shows up constantly outside fraud too — detecting unusual server metrics, unusual network traffic, or manufacturing defects are all the same underlying anomaly-detection problem applied to a different domain.

## Semi-supervised learning

A middle ground: you start with a small amount of labeled data plus a large amount of unlabeled data. The model trains on the small labeled set first, then uses what it's learned to label the remaining unlabeled data itself — this self-generated labeling step is called **pseudo-labeling**. The model is then re-trained on the combined, now-larger mix of real and pseudo-labeled data. This matters practically whenever labeling is expensive or slow but raw data is abundant — you get most of the benefit of a fully labeled dataset for a fraction of the labeling cost.

## Self-supervised learning

A related but distinct idea, and the one that actually underlies how today's LLMs get their initial broad knowledge: have the model generate its own pseudo-labels directly from the *structure* of unlabeled data, with **no human labeling step at all**, and then use those self-generated labels to solve problems that would traditionally need supervised learning.

The concrete mechanism is a **pretext task** — a task that isn't useful on its own, but forces the model to build a genuine internal representation of the data while solving it. Common pretext task shapes: predict any part of the input from another part, predict the future from the past, predict a masked word from the surrounding visible words, predict an occluded part of an image from the rest of it. A huge pile of raw, unlabeled text — say, a paragraph explaining what AWS is — naturally contains countless `(context) → (missing word)` pairs for free, with zero human annotation needed: mask out "companies" from a sentence, and the surrounding words *are* the label. Solving millions of these masked-word pretext tasks is literally how a model learns grammar, word meaning, and the relationships between words — it's the actual mechanism behind pretraining models like BERT and GPT, and it shows up in image recognition too (masking out patches of an image and predicting what's missing). After enough pretext-task training, the model has built a rich internal representation it can then apply to the real, "downstream" task you actually care about — which is often where supervised fine-tuning (covered in the Bedrock module) picks up from.

**The practical distinction worth keeping straight:** semi-supervised learning *starts* with some genuine human labels and bootstraps from there; self-supervised learning manufactures its own training signal entirely from the data's own structure, with no human labels involved at any point in the pretraining stage itself.
