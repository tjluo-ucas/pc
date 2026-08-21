---
title: "Resources"
description: "Parallel-computing tools, official cloud resources, experiment records, and security boundaries."
lang: en
translation_url: /resources/
permalink: /en/resources/
page_key: resources
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Resources</p><h1>Tools support evidence; they do not replace it</h1><p>Choose the smallest environment that can run, inspect, and reproduce the experiment. Probe current quotas and hardware at runtime.</p></div></section>
<div class="content-shell" markdown="1">

## Core toolchain

| Goal | Typical tools | Record |
|---|---|---|
| C/C++ and OpenMP | GCC/Clang, build tools, timers, race tools | compiler version, flags, threads, binding |
| CUDA | `nvidia-smi`, `nvcc`, CUDA Runtime | GPU/UUID, driver, toolkit, grid/block |
| MPI | Open MPI/MPICH, `mpicc`, `mpirun` | implementation, ranks, binding, node scope |
| Profiling | Nsight Compute/Systems or approved equivalent | metric definition, command, permission, scope |
| Reproduction | Git, shell, JSONL/CSV, notebooks | source hash, dependencies, seed, raw data |

## Official resource entry points

- [Google Colab FAQ](https://research.google.com/colaboratory/faq.html)
- [Kaggle Notebooks documentation](https://www.kaggle.com/docs/notebooks)
- [Lightning AI billing FAQ](https://lightning.ai/docs/overview/faq/billing)
- [NVIDIA Nsight Compute documentation](https://docs.nvidia.com/nsight-compute/)
- [OpenMP Specifications](https://www.openmp.org/specifications/)
- [MPI Forum Standards](https://www.mpi-forum.org/docs/)
- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)

## Experiment record template

```yaml
source_hash: "..."
hardware_fingerprint: "..."
os_compiler_driver_libraries: "..."
build_flags: "..."
threads_ranks_binding: "..."
input_seed: "..."
warmup_repetitions: "..."
correctness_oracle_tolerance: "..."
raw_samples: "results.jsonl"
statistical_summary: "median, dispersion"
known_limitations: "..."
```

## Security and copyright boundary

- never place API keys, access tokens, personal data, or protected course material in notebooks, logs, or repositories;
- do not publish instructor solutions, hidden tests, or copyrighted textbook PDFs;
- do not send unapproved material to external models;
- clear secrets and temporary private data before releasing a cloud runtime;
- cite the software, documentation, data, and generative AI actually used.

<div class="notice"><strong>Verification date</strong>Resource links and policy statements were last checked in the course specification on 2026-08-20. Quotas, prices, GPU models, and provider terms may change at any time and must be rechecked during the experiment.</div>
</div>
