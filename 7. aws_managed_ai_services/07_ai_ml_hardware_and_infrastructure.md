# AI/ML Hardware: GPU Instances, AWS Trainium, and AWS Inferentia

Every managed AI service covered in this module, plus SageMaker and Bedrock's own underlying infrastructure, ultimately runs on physical compute — and AWS's own custom silicon is specifically part of the "specialized CPU and GPUs for specific use-cases, for cost saving" reason these services can price the way they do. Worth a short, dedicated note even in an "I just call an API" mental model, because the choice of underlying hardware shows up directly in training time and inference cost whenever you step down a level, onto SageMaker or a self-managed deployment.

## GPU-based EC2 instances

The general-purpose path to running ML workloads on AWS: GPU-equipped EC2 instance families — the **P-series** (P3, P4, P5, and newer) for heavy training and large-scale inference, and the **G-series** (G3 through G6 and beyond) for graphics-adjacent and lighter inference workloads. These are standard NVIDIA GPUs inside an EC2 instance, the same approach you'd take on any cloud — flexible, broadly compatible with existing ML frameworks and tooling, but not purpose-built the way AWS's own chips are.

## AWS Trainium — purpose-built training silicon

Trainium is AWS's own custom ML chip, designed specifically for deep learning training at the scale modern models actually need — explicitly targeting 100-billion-plus-parameter models. **Trn1** instances, the original Trainium generation, pack 16 Trainium accelerators per instance, and AWS's own figures claim roughly a 50% cost reduction for training versus comparable GPU-based options.

The line has moved quickly since: **Trainium2** (Trn2 instances) claims up to 4x the performance of first-generation Trainium, with individual instances offering 192 vCPUs, 2 TiB of memory, and 3.2 Tbps of EFA v3 networking — and AWS's launch claim was 30–40% better price-performance than the equivalent generation of GPU-based P5 instances (a vendor figure from the 2024 launch, worth treating as directional rather than gospel). **Trainium3**, AWS's newest generation as of this writing, is built on a 3nm process and is explicitly positioned for agentic, reasoning, and video-generation workloads — AWS states roughly 2x the compute performance of Trainium2 (around 2.52 PFLOPS of FP8) and about 1.5x Trainium2's memory capacity.

## AWS Inferentia — purpose-built inference silicon

Inferentia is the inference-side counterpart to Trainium: a chip built specifically to deliver high-throughput, low-cost inference rather than training. **Inf1** and **Inf2** instances are powered by Inferentia, with AWS claiming up to 4x the throughput and roughly 70% lower cost versus comparable GPU-based inference options. As of this research, there's no clear, officially confirmed successor generation beyond Inferentia2 — worth re-checking the current AWS Inferentia page directly before assuming a newer chip exists, since this is exactly the kind of fast-moving hardware-roadmap detail that goes stale quickly.

## The environmental angle

AWS specifically positions Trainium and Inferentia as having the **lowest environmental footprint** among its ML compute options — a genuine side-benefit of purpose-built silicon (less wasted compute per unit of useful training/inference work translates directly into less energy per task), and one that occasionally shows up as an explicit exam point given how much AWS messaging currently emphasizes sustainability.

**Production insight:** none of this changes how you call a managed AI service or Bedrock model — AWS picks the hardware underneath those for you. It matters the moment you step down a level: training or hosting your own model on SageMaker, or self-hosting an open-source model via Custom Model Import, is where choosing Trainium/Inferentia over a standard GPU instance becomes your own decision, with the usual trade-off that purpose-built silicon needs code compiled against AWS's Neuron SDK rather than running an arbitrary off-the-shelf framework unmodified — worth validating that your specific model architecture and tooling are actually supported before committing a production training job to it.
