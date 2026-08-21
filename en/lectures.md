---
title: "Parallel Models"
description: "Knowledge map for architectures, OpenMP, CUDA, MPI, performance engineering, and integrated development."
lang: en
translation_url: /lectures/
permalink: /en/lectures/
page_key: lectures
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Knowledge map</p><h1>Architecture, models, and performance evidence</h1><p>API recall is not mastery. Students explain parallel semantics, predict failure paths, and validate a performance model.</p></div></section>
<div class="content-shell" markdown="1">

## 0. Disciplinary core: parallelism is constrained system design

Parallel computing joins four inseparable acts: **decompose the problem, execute concurrently, coordinate state, and prove value**. Launching multiple threads, kernels, or ranks proves only that a mechanism was used. A parallel-computing claim needs correct output, concurrency safety, better end-to-end behavior, and an explained scaling boundary.

## 1. Architecture and performance foundations

- shared/distributed memory, SIMD/MIMD, processes, and threads;
- caches, locality, consistency, interconnects, and communication cost;
- task/data partitioning, dependence graphs, load balance, and limits of automatic parallelization;
- (T_p), speedup, efficiency, Amdahl's law, strong and weak scaling.

## 2. OpenMP: shared-memory parallelism

The goal is not simply adding `parallel for`. Students reason about shared/private state, reductions, schedule costs, and synchronization boundaries; compare static/dynamic/guided scheduling; use atomic/critical/lock/task; and diagnose races, dependencies, cache effects, and false sharing.

## 3. CUDA: massive threading and memory hierarchy

Students learn host/device cooperation, grids, blocks, warps, kernels, synchronization, and error checks. Evaluation separates kernel-only from end-to-end time and compares global/shared/constant memory behavior, coalescing, divergence, block configurations, and transfers.

## 4. MPI: message passing

Ranks, point-to-point operations, and message matching lead to collectives such as Reduce, Gather, Scatter, and Broadcast, then derived datatypes and nonblocking completion. Timeouts, call order, and message graphs expose deadlocks; latency and bandwidth form a communication-cost model.

## 5. Loops, task graphs, and integrated development

Analyze loop dependence, granularity, locality, and critical paths. Propose multiple partitions for workloads such as sorting, histograms, integration, linear algebra, and N-body. D4/D5 tasks compare the applicable boundaries of OpenMP, CUDA, and MPI rather than claiming one universal winner.

## 6. Reproducible performance engineering

Every formal performance experiment records:

```text
hardware fingerprint + OS/compiler/driver/library versions
source hash + build flags + binding/affinity
input + random seed + warm-up + repetitions
raw samples + statistic + correctness result
```

A single timing, screenshot, or chart without its environment is not mastery evidence.

## 7. Codex collaboration and the human judgment boundary

Codex can investigate code, propose partitions, add error checks, run scripts, compare diffs, and organize experiment records. Learners still answer independently:

- Why is this work parallelizable, and is the dependence model complete?
- Why is the oracle trustworthy, and how are tolerance and nondeterminism handled?
- Which timing scope and resource budget correspond to the real objective?
- Is the observed bottleneck algorithmic, implementation, system, or measurement error?
- Why should the conclusion hold—or fail—on another device, scale, or input?

Agent output is a **hypothesis awaiting verification**. Actual builds and runs, deterministic/statistical checks, profilers, scaling, and explain-back turn it into course evidence.
</div>
