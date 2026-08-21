---
title: "Schedule"
description: "Eleven-week theory/practice sequence and eight-stage laboratory path."
lang: en
translation_url: /schedule/
permalink: /en/schedule/
page_key: schedule
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Course schedule</p><h1>Eleven theory weeks, eight laboratory stages</h1><p>The sequence defines prerequisite order; offering dates and overlap between theory and labs require instructor confirmation.</p></div></section>
<div class="content-shell" markdown="1">

## Theory and practice sequence

| Week | Topic | Observable outcome | Difficulty |
|---:|---|---|---|
| 1 | Need, architectures, caches, shared/distributed memory, SIMD/MIMD | Classify architectures and explain locality | D0–D1 |
| 2 | Interconnects, programming models, deadlock, consistency | Compare networks and identify risks | D1–D2 |
| 3 | Performance analysis and parallel design | Compute speedup/efficiency and explain Amdahl limits | D2 |
| 4 | OpenMP I | Use parallel regions, scope, reduction, and partitioning | D1–D2 |
| 5 | OpenMP II | Compare schedules, synchronize, and diagnose false sharing | D2–D3 |
| 6 | CUDA I | Write a kernel and explain the hierarchy and CPU/GPU roles | D1–D2 |
| 7 | CUDA II | Analyze memory, synchronization, locality, and time | D2–D3 |
| 8 | MPI I | Use Send/Recv and principal collectives | D1–D2 |
| 9 | MPI II | Use derived types and nonblocking calls while avoiding deadlock | D2–D3 |
| 10 | Loop dependence, locality, task graphs | Transform and partition work from dependencies and cost | D3–D4 |
| 11 | Parallel development and N-body | Design and compare OpenMP/CUDA/MPI solutions | D4–D5 |

## Eight-stage laboratory path

| Stage | Suggested time | Core gate |
|---|---:|---|
| PC-L0 Environment | 1 week | Toolchain, launchers, versions, hardware, minimal program |
| PC-L1 OpenMP foundations | 1 week | Serial oracle, scope/reduction, thread matrix |
| PC-L2 OpenMP tuning | 1 week | Race checks, tasks/locks/false sharing, comparison |
| PC-L3 CUDA foundations | 1 week | CPU oracle, tolerance, grid/block, GPU logs |
| PC-L4 CUDA tuning | 1 week | Memory/synchronization/configuration matrix and profiler evidence |
| PC-L5 MPI foundations | 1 week | Multi-process correctness, message/process matrix, raw times |
| PC-L6 MPI advanced | 1 week | Deadlock timeout, communication model, scaling |
| PC-L7 Integrated report | 1 week | Reproducible package, limitations, comparison, defense |

## Weekly learning loop

1. prepare the architecture, semantic, or performance model;
2. complete the approximately five-minute in-class quiz;
3. submit existing reasoning for three exercises;
4. receive gap feedback and the minimum useful hint;
5. implement and pass the correctness gate first;
6. run the performance matrix and retain raw data;
7. explain failures, counterexamples, bottlenecks, and the next change.

<div class="notice"><strong>Calendar boundary</strong>Serial delivery of 11 theory weeks plus eight lab stages would require 19 weeks. A shorter offering must publish an instructor-approved overlap, merge, or selection plan.</div>
</div>
