# Vision: Amazon Rekognition

Rekognition finds objects, people, text, and scenes in images and video using ML, and adds facial analysis and facial search on top — all through plain API calls, no model training required for the base capabilities. The full feature list the exam cares about: **labeling** (identifying objects like "dog," "car," "person"), **content moderation** (flagging inappropriate content), **text detection** (reading text that appears inside an image, like a street sign or a race bib), **face detection and analysis** (estimating age range, gender, and emotional expression), **face search and verification** (matching a face against a known database, for things like user verification or people-counting), **celebrity recognition**, and **pathing** (tracking motion across a video — the classic example being tracking player movement in a sports broadcast for analytics).

## Custom Labels

The built-in labels cover generic objects, but a real business usually needs to recognize *its own* specific things — a company logo, a particular product on a shelf (a well-known real-world case: the NFL uses this to find its own logo across social media posts). Custom Labels handles exactly this: you label a set of training images yourself, upload them to S3, and Rekognition trains a custom model from them — needing only a few hundred images or fewer, which is a dramatically lower bar than training a vision model from scratch would require. Every subsequent image gets classified against your custom categories automatically.

## Content Moderation

Rekognition can automatically detect inappropriate, unwanted, or offensive content in images and video — the standard use case being filtering harmful content out of social media, broadcast media, or advertising before it ever reaches a human reviewer. In practice this is framed as a **confidence-threshold** system: Rekognition's `DetectModerationLabels` API returns moderation labels with a confidence score, your application passes anything above the threshold straight through, and routes only the genuinely uncertain cases to a human — AWS's own framing is that this cuts human review volume down to roughly 1–5% of total content volume, rather than reviewing everything manually.

That human-review step is handled by **Amazon Augmented AI (A2I)**, covered in depth in the next file — Rekognition's moderation output feeds directly into an A2I human review workflow for exactly the low-confidence cases that need a second opinion.

**Custom Moderation Adaptors** extend this further: you provide your own labeled set of images to teach Rekognition a moderation category specific to your platform (something generic moderation wouldn't catch, or a stricter/looser threshold for your specific community standards), improving accuracy for your particular use case rather than relying purely on AWS's general-purpose moderation model.

A concrete end-to-end flow, matching how this actually gets wired into a real chatbot or image-generation feature: a user requests an image be generated → the application calls `DetectModerationLabels` on the result before ever showing it to anyone → labels come back → if clean, the image passes through to the user; if flagged, it gets held for review instead.

**Production insight:** content moderation thresholds are a genuine trade-off, not a "set and forget" configuration — too strict and you burn human-review capacity on obviously-fine content; too loose and harmful content slips through. Treat the threshold the same way you'd treat a Bedrock Guardrail's strength setting (see `05_bedrock_guardrails_agents_and_monitoring.md`): start conservative, monitor what actually gets flagged, and tune based on real traffic rather than a one-time guess.
