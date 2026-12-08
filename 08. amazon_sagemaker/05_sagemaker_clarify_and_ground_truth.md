# SageMaker Clarify & Ground Truth

Both tools in this file bring **humans and fairness checks** into the ML lifecycle — Clarify by measuring bias and explaining predictions, Ground Truth by using human labelers and human feedback to actually build and refine a model in the first place. They show up at different points in the workflow, but both exist because "the model produces an answer" isn't, on its own, enough to trust or deploy it responsibly.

## SageMaker Clarify

Clarify is a set of tools for two related jobs: **evaluating and comparing models** (including Foundation Models, and even human-factor qualities like friendliness or humor — using an AWS-managed evaluation team or your own employees, against built-in or your own datasets, with built-in metrics and algorithms), and **explaining how a model actually makes its predictions**. Clarify is part of SageMaker Studio.

### Model explainability

A model that only returns an answer, with no reasoning attached, is hard to trust and hard to debug — Clarify's explainability tools exist to answer exactly the questions that come up once a model is making consequential decisions: *"Why did the model predict a negative outcome — like a loan rejection — for this specific applicant?"* or *"Why did the model get this particular prediction wrong?"* This matters at two different points: **before deployment**, to understand a model's overall characteristics and catch problems while they're still cheap to fix; and **after deployment**, to debug specific predictions that look wrong or get challenged by an affected customer. Together, this is what actually increases trust in a model being used for anything with real consequences for people.

### Bias detection

Clarify can detect and explain bias in both your **datasets** and your **models**, using statistical metrics — you specify the input features to check, and bias gets detected automatically against those features rather than requiring you to already know where to look.

It's worth being precise about the different *kinds* of bias that can creep in, since they call for genuinely different fixes:

- **Sampling bias** — the training data doesn't represent the full population fairly, so the model over-represents or disproportionately affects certain groups. Example: an algorithm flags people from specific ethnic groups disproportionately because the training data itself skewed that way — the fix here is typically **data augmentation for imbalanced classes**, not a change to the model architecture.
- **Measurement bias** — the tools or measurement process used to collect the data were themselves flawed or skewed, so the data is wrong before a model ever touches it.
- **Observer bias** — the person collecting or interpreting data brought their own biases into the process, affecting the results.
- **Confirmation bias** — people interpreting or favoring information that confirms what they already believed; this one applies to human decision-making around a model's output far more than to the model's own automated behavior.

The practical reason to keep these distinct in your head: "my model is biased" has at least four genuinely different root causes, and the fix for a sampling-bias problem (collect more representative data, or augment underrepresented classes) does nothing for a measurement-bias problem (the instrumentation collecting the data needs to be fixed instead).

## SageMaker Ground Truth

Ground Truth is SageMaker's data-labeling and human-feedback service — the tool for turning raw, unlabeled data into the labeled training data a supervised model actually needs (the canonical example: labeling images as "dog" or "cat"), and for incorporating direct human judgment into model evaluation and refinement.

A labeling job can route work to **Amazon Mechanical Turk** workers (a public, on-demand crowd workforce), your own employees, or third-party vendor workforces, depending on how sensitive or specialized the labeling task is — a medical-image labeling task, for example, needs a qualified workforce in a way that labeling product-category images generally doesn't. **SageMaker Ground Truth Plus** is a more managed variant of this: rather than you building and managing your own labeling workflow and workforce, AWS runs an expert labeling workforce on your behalf — a hands-off, higher-cost option for teams that want labeled data without operating the labeling pipeline themselves.

Ground Truth's second role is central to **Reinforcement Learning from Human Feedback (RLHF)**: model review, customization, and evaluation that aligns a model's outputs to actual human preferences. Mechanically, this is reinforcement learning where human feedback — a person rating or ranking candidate outputs — feeds directly into the model's reward function, the same underlying mechanism covered for Bedrock's **Reinforcement Fine-Tuning** in `03. amazon_bedrock_and_genai/03_bedrock_model_customization_and_fine_tuning.md`. Ground Truth is the tool for actually *collecting* that human-preference data (via Mechanical Turk, your own employees, or a vendor), which an RFT-style training job then consumes as its reward signal.

**Production insight:** the single biggest lever for improving a struggling supervised model is very often not a smarter algorithm — it's cleaner, more representative labeled training data. Ground Truth's labeling side and Clarify's sampling-bias detection are two tools that attack the exact same real-world failure mode from opposite ends: Clarify tells you *that* your data is unrepresentative, and Ground Truth is one of the practical tools for actually fixing it.
