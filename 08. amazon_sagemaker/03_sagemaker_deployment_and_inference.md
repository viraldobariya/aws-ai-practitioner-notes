# SageMaker Deployment, Inference & Canvas

## Deploying a trained model

Once a model is trained, SageMaker deploys it with one click (or one API call), handles automatic scaling, and leaves no servers for you to personally manage — a real managed solution rather than a self-hosted inference server you'd have to patch and scale yourself. The actual choice you make at deployment time is *which of four inference types* fits your traffic pattern, and that choice is really a trade-off between latency, payload size, and cost — not a trade-off in prediction quality, since the same trained model sits behind every option.

## The four inference types

**Real-time inference** — a persistent endpoint that answers one prediction request at a time, with low latency (milliseconds to a few seconds). This is the option for anything a user is actively waiting on — a web or mobile app showing a live prediction. You configure the instance type (CPU or GPU) and auto-scaling yourself.

**Serverless inference** — the same low-latency shape, but with no instances to size or manage — SageMaker handles RAM selection and auto-scaling out of the box. It's built for traffic that's sporadic, with real idle periods between spikes, where paying for an always-on real-time endpoint would be wasteful. The trade-off: it can tolerate **cold starts** (a delay the first time a request arrives after idle time) — fine for traffic that can absorb a little extra latency occasionally, wrong for something that must always respond instantly.

**Asynchronous inference** — for large payloads (up to 1 GB) and long processing times, where "near real-time" is good enough but a synchronous request/response isn't practical. The request and the resulting output both live in Amazon S3 rather than flowing directly through the API call — your application drops a payload in a staging bucket, the request joins a job queue, and results land back in S3 once processing finishes.

**Batch transform** — for running predictions across an entire dataset at once (many records, not one), rather than live traffic at all. Same S3-in/S3-out shape as asynchronous inference, but built for bulk, concurrent processing rather than individual, queued requests.

| Inference type | Latency | Payload size | Max processing time | Use case |
|---|---|---|---|---|
| Real-time | Low (ms–seconds) | Up to 25 MB (one record) | Max 60 seconds | Fast, near-instant predictions for web/mobile apps |
| Serverless | Low (ms–seconds) | Up to 4 MB (one record) | Max 60 seconds | Sporadic, short-term inference without managing infrastructure; can tolerate cold starts |
| Asynchronous | Medium–high ("near real-time") | Up to 1 GB (one record) | Max 1 hour | Large payloads or workloads needing longer processing |
| Batch transform | High (minutes–hours) | Up to 100 MB per invocation (per mini-batch) | Max 1 hour | Bulk processing across large datasets, concurrently |

**Production insight:** the single most common deployment mistake is picking real-time inference by default because it's the familiar option, when the actual traffic pattern is genuinely sporadic — that's exactly the case Serverless Inference exists for, and it avoids paying for idle real-time capacity. The reverse mistake also happens: putting something genuinely latency-critical behind Serverless and then being surprised by cold-start latency during a usage spike.

## SageMaker Canvas

Canvas is SageMaker's **no-code, visual-interface** option — built for business analysts and other non-coding users who still need to build or use ML models, not just data scientists working in Studio. It gives you two distinct paths to a working model:

**Ready-to-use models** — Canvas exposes pre-built models for common tabular, NLP, and computer-vision tasks (sentiment analysis, object detection, text detection in images, entity extraction) with zero model-building required. These aren't Canvas's own models — they're powered directly by the underlying AWS Managed AI Services (Amazon Rekognition, Amazon Comprehend, Amazon Textract — all covered in `07. aws_managed_ai_services/`), surfaced through a no-code interface. Canvas also offers access to ready-to-use generative models sourced from Bedrock and JumpStart.

**Build your own custom model** — for cases the ready-to-use models don't cover, Canvas runs **AutoML**, powered by SageMaker Autopilot, trying many candidate models against your dataset (regression, classification, time-series forecasting, NLP, computer vision, and even fine-tuning Foundation Models) and selecting the best-performing one automatically — again, without you writing training code. Canvas leans on Data Wrangler under the hood for the data-preparation step, and newer versions add a chat interface where Amazon Q Developer guides a user through the end-to-end workflow.

Canvas is part of SageMaker Studio (not Unified Studio, as of this writing — see the naming note in `01_sagemaker_studio_and_data_preparation.md`), and a model built in Canvas can be registered into SageMaker Model Registry and shared with Studio users for further work, or plugged directly into Amazon QuickSight dashboards so analysts can get model-driven predictions on new data right inside a BI dashboard, without needing to call an API themselves.

The practical positioning: Canvas is the tool to reach for when the person who needs a prediction isn't, and doesn't want to become, a coder — it trades some flexibility for genuinely zero-code access to both AWS's pre-built AI services and real custom-model AutoML.
