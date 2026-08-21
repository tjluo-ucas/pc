---
title: "Evidence Capstone"
description: "Integrated OpenMP, CUDA, or MPI project and its reproducible delivery requirements."
lang: en
translation_url: /project/
permalink: /en/project/
page_key: project
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Evidence capstone</p><h1>Defend a parallel solution with experiments</h1><p>The goal is not the most attractive speedup curve; it is an engineering claim that others can inspect, challenge, and rerun.</p></div></section>
<div class="content-shell" markdown="1">

## Project task

Select N-body, sorting, histogram, numerical integration, linear algebra, or an approved unfamiliar workload. Implement a trusted serial baseline and at least two candidate parallel solutions, either different partitions in one model or alternatives across OpenMP, CUDA, and MPI.

## Required delivery

1. problem, input range, correctness definition, numerical tolerance, and resource budget;
2. serial/small-scale oracle plus normal, boundary, and failure tests;
3. task/data partition, synchronization, communication, and memory design;
4. at least two alternatives and their hypotheses, including expected counterexamples;
5. reproducible source, build/run scripts, and minimal data;
6. hardware fingerprint, versions, flags, binding, seed, warm-up, and repetitions;
7. raw times, speedup/efficiency, strong/weak scaling, or the applicable matrix;
8. failures, limitations, validity boundary, AI-use record, and independent defense.

## Quality gates

| Gate | Pass condition | Blocking example |
|---|---|---|
| G0 Scope | Problem, environment, budget, and success are explicit | “As fast as possible” |
| G1 Correctness | Oracle, boundaries, tolerances, and failures pass | One input only |
| G2 Concurrency safety | Race/deadlock risks have checks and bounds | Occasional success |
| G3 Measurement | Environment, raw samples, and statistics are complete | Fastest run only |
| G4 Scalability | Thread/process/size matrix and bottleneck explanation | One-point speedup |
| G5 Transfer/defense | Trade-offs, counterexamples, and boundaries are explained | Generated code cannot be explained |

## Evaluation principle

Offering weights require instructor approval. The public rubric defines quality dimensions only: correctness, parallel design, reproducibility, performance explanation, limitations, and independent defense. A larger speedup cannot compensate for wrong output, irreproducibility, false hardware claims, or reliance on protected solutions.
</div>
