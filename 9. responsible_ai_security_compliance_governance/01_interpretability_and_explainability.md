# Interpretability & Explainability

## Two words that sound synonymous but aren't

**Interpretability** is the degree to which a human can understand the *cause* of a model's decision — real access into the system, such that a human can genuinely answer "why and how" did the model arrive at this output. It's a property of the model's own internal structure.

**Explainability** is a weaker, more practical cousin: being able to understand the *nature and behavior* of a model — look at its inputs and outputs and explain the relationship between them — without necessarily understanding exactly how the model internally arrived at that conclusion. Explainability can sometimes be enough, even when full interpretability isn't achievable or practical.

The distinction matters because of a real trade-off worth internalizing: **high transparency tends to mean high interpretability, which tends to mean poorer raw performance.** Simple, fully interpretable models (linear regression, decision trees, logistic regression, naive Bayes) sit at one end of the spectrum; high-performing but far less interpretable models (k-nearest neighbors, support vector machines, ensemble methods, and neural networks) sit at the other. This is a real, structural tension in ML, not just an AWS exam talking point — it shows up constantly in regulated industries (lending, healthcare, insurance) where a model that performs 2% better but can't explain its decisions may be legally unusable, regardless of how good its accuracy is.

```
Interpretability
  High │ Linear Regression
       │   Decision Tree
       │     Logistic Regression
       │       Naive Bayes
       │         K-Nearest Neighbors
       │           Support Vector Machines
       │             Ensemble Methods
   Low │               Neural Networks
       └──────────────────────────────────
         Low              Performance             High
```

## Decision Trees as the canonical high-interpretability example

Decision Trees are a supervised learning algorithm used for both classification and regression. They split data into branches based on feature values, using simple rules — "is income greater than $50K?", "is credit history good, bad, or unknown?" — and each path down the tree ends in a clear, human-readable outcome (e.g. Low Risk, Moderate Risk, High Risk for a loan application). That's exactly what makes them easy to interpret: the whole decision process is a readable flowchart, not a black box. The real-world trade-off is overfitting — a tree with too many branches starts memorizing the training data's quirks rather than learning a generalizable rule, which is why decision trees are often used inside ensemble methods (like Random Forests) that average many shallow trees together to get both reasonable interpretability and better generalization.

## Partial Dependence Plots (PDPs)

A PDP shows how a single feature influences the predicted outcome while holding every other feature constant — effectively asking "if I only change this one input, how does the prediction move?" This is particularly valuable for genuinely "black box" models like neural networks, where you can't read a flowchart the way you can with a decision tree, but you can still probe the model's behavior empirically, one feature at a time. PDPs are an explainability tool, not an interpretability one — they help you understand *what the model does* in response to a feature, without requiring you to understand *how* the model's internals produced that behavior.

## Human-Centered Design (HCD) for Explainable AI

HCD is a design approach that puts human needs first when building AI systems that people have to act on, structured around three goals:

- **Amplified decision-making** — minimizing risk and errors in stressful or high-pressure environments (think an ER triage assistant, not a product recommendation widget), by designing for clarity, simplicity, usability, and for reflexivity and accountability — letting a human actually reflect on *why* a decision was made, and hold someone accountable for it.
- **Unbiased decision-making** — making sure the decision process itself is free from bias, and training the humans in the loop to recognize and mitigate their own biases rather than assuming the AI alone solves this.
- **Human and AI learning together** — cognitive apprenticeship (the AI system learning from human instructors and experts, not just from a static dataset), personalization to the specific needs of a given human learner, and user-centered design that stays accessible to a wide range of users, not just power users.

The production-relevant takeaway across all three of these: explainability features (PDPs, Model Cards, SHAP-style feature attribution, SageMaker Clarify's explainability reports) only create real value if the humans receiving them are actually equipped — by training and by interface design — to act on what they're being shown. A beautifully explainable model report that nobody on the team knows how to read accomplishes nothing.
