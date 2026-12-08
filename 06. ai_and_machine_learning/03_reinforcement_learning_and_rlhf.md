# Reinforcement Learning & RLHF

## What is Reinforcement Learning?

Reinforcement Learning (RL) is a fundamentally different paradigm from supervised or unsupervised learning: there's no labeled dataset at all. Instead, an **agent** learns to make decisions by taking **actions** inside an **environment**, aiming to maximize cumulative **reward** over time, purely through trial and error.

The five core concepts, worth having pinned down precisely since they get reused by name constantly:

- **Agent** — the learner/decision-maker.
- **Environment** — the external system the agent interacts with.
- **Action** — a choice the agent can make.
- **Reward** — feedback the environment gives back based on the action taken.
- **State** — the environment's current situation.
- **Policy** — the agent's strategy for picking an action given a state.

**The loop:** the agent observes the current state → picks an action based on its policy → the environment transitions to a new state and hands back a reward → the agent updates its policy to make better decisions next time → repeat, many times over, until the policy converges toward good behavior.

```
Agent observes State
  → picks Action (per current Policy)
    → Environment returns new State + Reward
      → Agent updates Policy
        → repeat
```

**Worked example — a robot navigating a maze:** the robot (agent) observes its position (state), picks a direction to move (action), and gets a reward signal shaped by hand: −1 for an ordinary step (so it's incentivized to find the shortest path), −10 for hitting a wall (actively discouraged), +100 for reaching the exit (the actual goal). Over many simulated attempts, the robot's policy shifts toward routes that reliably reach the exit fast while avoiding walls — it's genuinely *learning from its own mistakes and successes*, not following a programmed path.

**Real applications worth having ready:** game-playing AI (Chess, Go — famously AlphaGo), robotics (navigating and manipulating objects in a changing environment), finance (portfolio management, trading strategy), healthcare (optimizing treatment plans), and autonomous vehicles (path planning and real-time decision-making).

## RLHF — Reinforcement Learning from Human Feedback

RLHF is the specific technique that took RL out of robotics/game-playing and made it central to how every modern chat-tuned LLM gets its final polish. The core idea: take an ordinary RL reward function and build it directly out of **human judgments of quality**, rather than a hand-coded score like the maze example above — this makes the resulting model's behavior genuinely more aligned with what humans actually want, not just whatever a programmer thought to reward numerically.

**How it actually works, end to end (the course's own internal-knowledge-chatbot example):**

1. **Data collection** — gather a set of human-written prompts and human-written reference responses (e.g. *"Where is the location of the HR department in Boston?"* with a correct human answer attached).
2. **Supervised fine-tuning** — fine-tune an existing base model on this internal data so it can generate its own candidate responses to the same prompts, and compare those mathematically against the human-written references. This is exactly the SFT process covered in the Bedrock module (`03_bedrock_model_customization_and_fine_tuning.md`) — RLHF's first stage is ordinary supervised fine-tuning, not something separate.
3. **Build a reward model** — for the same prompt, humans are shown multiple candidate responses and indicate which one they prefer. A separate **reward model** is trained on these preference comparisons, so it learns to predict, numerically, how a human would likely rate any new response.
4. **Optimize with reinforcement learning** — the reward model now acts as the reward function in an ordinary RL loop (industry practice commonly uses **PPO** — Proximal Policy Optimization — for this step, though the course itself doesn't name the specific RL algorithm). This final stage can run fully automated, with no human in the loop per-example, since the reward model has already internalized what humans tend to prefer.

RLHF is used throughout modern GenAI, including essentially every mainstream LLM you'd call "aligned" or "helpful." A concrete before/after the course highlights: grading machine translation output from merely "technically correct" to something that actually reads as natural, human-sounding language — a distinction a plain word-overlap metric like BLEU would never capture, but a human-preference-trained reward model does.

**Where this connects back to the Bedrock module:** Bedrock's **Reinforcement Fine-Tuning (RFT)** feature (`03_bedrock_model_customization_and_fine_tuning.md`) is a managed, more flexible generalization of this same idea — instead of being locked into a single human-preference reward model, RFT lets you plug in either a Lambda-based objective reward function *or* an LLM-as-judge subjective reward function. RLHF, as described here, is really the specific, historically foundational case of "reward function = a trained human-preference model."
