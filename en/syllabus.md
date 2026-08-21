---
title: "Syllabus"
description: "Course purpose, outcomes, teaching model, assessment boundary, and AI-use policy for Parallel Computing."
lang: en
translation_url: /syllabus/
permalink: /en/syllabus/
page_key: syllabus
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Course syllabus</p><h1>From architecture to reproducible parallel programs</h1><p>OpenMP, CUDA, and MPI provide the practice spine for correctness, communication and synchronization analysis, performance tuning, and cross-model transfer.</p></div></section>

<div class="content-shell" markdown="1">

## Course purpose

The course begins with hardware and performance foundations, advances through shared-memory, GPU, and distributed-memory models, and culminates in integrated workloads such as N-body. Students learn to partition work, verify correctness, analyze communication and synchronization, and tune performance.

## Learning outcomes

Students completing the course should be able to:

1. distinguish shared/distributed memory, SIMD/MIMD, processes, and threads, and explain caches, locality, and interconnects;
2. analyze speedup, efficiency, Amdahl limits, communication/computation costs, and scalability;
3. use OpenMP for partitioning, reduction, scheduling, and synchronization while diagnosing races and false sharing;
4. organize CUDA grids, blocks, warps, kernels, and memory levels and explain CPU/GPU cooperation;
5. use MPI point-to-point, collective, derived-type, and nonblocking communication while avoiding deadlock;
6. compare parallel solutions for the same workload with reproducible correctness and performance evidence.

## Learning organization

- **Theory and practice:** 11 weeks, with three progressively generated exercises per approved topic;
- **Laboratory path:** eight stages covering environment, OpenMP, CUDA, MPI, and final reporting;
- **Evidence loop:** predict/design → implement → validate against an oracle → measure → challenge → revise;
- **Fading scaffold:** D0–D1 concept diagnosis progresses to D5 transfer on an unfamiliar workload.

Any compression, overlap, or removal required to fit the 11-week theory and eight-stage lab paths into an offering requires instructor approval.

## Confirmed assessment facts

| Component | Confirmed rule | Status |
|---|---|---|
| Weekly in-class quiz | About five minutes on a phone; aggregate is 10% | Source-confirmed |
| Weekly AI practice | Diagnosis and targeted remediation | Grading not specified |
| OpenMP/CUDA/MPI labs | Two weeks per model, introductory and advanced | Weight not specified |
| Integrated report | Wrap-up, support, and reproducible report | Rubric/weight not specified |
| Midterm/final/attendance | No formal rule in the source | Instructor decision required |

<div class="notice"><strong>No invented weighting</strong>The site does not manufacture a complete 100% table beyond the confirmed 10% quiz fact. Weights, deadlines, late work, resubmission, teams, and feedback timing belong to the approved offering-specific Assessment Policy.</div>

## Evidence principles

- correctness passes a serial/small-scale oracle plus boundary and failure tests first;
- performance claims include environment, input, compiler flags, warm-up, repetitions, and raw samples;
- race/deadlock claims require tooling, timeouts, scheduling perturbation, and failure boundaries;
- D4/D5 work includes alternatives, counterexamples, scaling, and independent explanation;
- final grades, integrity findings, and anomalous performance results remain instructor decisions.

## AI agents and academic integrity

AI may explain concepts, diagnose code, propose tests, and compare alternatives. It cannot replace compilation, deterministic oracles, race/deadlock checks, or real performance experiments. Before a deadline, students must not request or submit a complete implementation closely matching the assigned task. Every submission discloses agent use and independent verification, and the student must explain all critical code and claims.

## Prerequisites and environment

- C/C++, command-line, Git, and basic Linux proficiency;
- foundations in data structures, algorithms, computer organization, or operating systems;
- ability to read English technical documentation and record an experiment;
- approved local or cloud GPU/MPI resources may be used, but simulated results must never be presented as real hardware measurements.

</div>
