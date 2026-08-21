---
title: "Laboratories"
description: "PC-L0 through PC-L7 labs, correctness gates, performance evidence, and cloud reproduction boundaries."
lang: en
translation_url: /labs/
permalink: /en/labs/
page_key: labs
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Laboratories</p><h1>The correctness gate comes before the performance chart</h1><p>Every experiment must reproduce from a clean environment and retain the real environment, build commands, raw logs, failures, and statistical method.</p></div></section>
<div class="content-shell" markdown="1">

## PC-L0: Environment and baseline

Establish Linux/SSH access, compilers, launchers, hardware, and versions. Run a minimal program and preserve commands and logs. Probe the actual availability of `gcc/g++`, OpenMP, `nvcc`/GPU, and `mpicc`/`mpirun` rather than guessing from the platform name.

## PC-L1–L2: OpenMP

- foundations: scope, reductions, and scheduling with histograms, Monte Carlo π, sorting, or an equivalent task;
- advanced: dependencies, locks, tasks, and false sharing in loops, merges, linear algebra, or N-body;
- evidence: serial oracle, boundary tests, thread/schedule matrix, race checks, speedup and efficiency.

## PC-L3–L4: CUDA

- foundations: an integration, dot-product, or equivalent kernel with uneven sizes and numerical tolerance;
- advanced: partitioning, shared memory, synchronization, coalescing, sorting, or N-body;
- evidence: CPU oracle, GPU/driver information, grid/block settings, kernel-only and end-to-end time, profiler or equivalent metrics.

## PC-L5–L6: MPI

- foundations: histogram, π, global sum, matrix-vector, or ping-pong;
- advanced: merge, redistribution, nonblocking calls, derived types, or N-body;
- evidence: multi-process correctness, timeout, message/process/size matrices, compute/communication decomposition, scaling.

## PC-L7: Integrated report

Compare at least two parallel solutions on the same workload, or transfer the method to an unfamiliar workload. Deliver a reproducible package, raw data, charts, failures, limitations, and an oral or written defense.

## AI_Tutoring lab checkpoints

Every experiment follows the same loop:

1. **Pre-predict:** submit dependence, correctness risk, bottleneck, and expected scaling first;
2. **Attempt first:** provide code, commands, logs, or analysis before core hints;
3. **Evidence diagnosis:** the tutor separates concept, implementation, environment, verification, and explanation gaps;
4. **Bounded hint:** support escalates from questions to methods without releasing a same-task complete implementation;
5. **Deterministic checks:** run builds, tests, oracle, timeout, and log-schema checks;
6. **Explain-back:** explain the agent advice, adoption/rejection, and observed change;
7. **Transfer probe:** test mastery on a new input, scale, schedule, device, or workload.

<div class="notice"><strong>Codex protocol</strong>Use an agent to investigate, propose candidates, add tests, and run scripts. Preserve an AI-use record and link every critical suggestion to actual execution or a counterexample. Generated code that cannot be explained does not pass a lab gate.</div>

## Cloud GPU/MPI resource guidance

When local tools such as `nvcc`, `nvidia-smi`, `mpicc`, or `mpirun` are absent, an instructor-approved cloud runtime may be considered:

- [Google Colab FAQ](https://research.google.com/colaboratory/faq.html)
- [Kaggle Notebooks documentation](https://www.kaggle.com/docs/notebooks)
- [Lightning AI billing FAQ](https://lightning.ai/docs/overview/faq/billing)
- [NVIDIA Nsight Compute documentation](https://docs.nvidia.com/nsight-compute/)

<div class="notice"><strong>Resources change</strong>GPU models, quotas, free hours, profiler permissions, and prices are dynamic. Probe the runtime, consult current provider terms, and protect secrets and private data. Students need not register for every provider, and payment is not implied.</div>

## Cloud-claim boundaries

- validate CUDA against a CPU oracle before reporting kernel-only and end-to-end time;
- warm up and repeat, then report median and dispersion rather than the fastest run;
- MPI in free notebooks is usually single-node multi-process and cannot establish InfiniBand/RDMA multi-node performance;
- multiple ranks invoking GPUs is not necessarily CUDA-aware MPI device-buffer transport;
- retain environment, GPU UUID, source hash, raw JSONL, and summary—not screenshots alone.

</div>
