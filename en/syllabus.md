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

Following the disciplinary framing in the [LLNL parallel-computing tutorial](https://hpc.llnl.gov/documentation/tutorials/introduction-parallel-computing-tutorial) and the [ACM Parallel and Distributed Computing knowledge area](https://csed.acm.org/knowledge-areas-parallel-and-distributed-computing-pd-cs2013-version/), parallel computing uses multiple compute resources simultaneously on a decomposable problem and obtains value through control, coordination, and performance analysis. It is not synonymous with concurrency syntax, GPU programming, or “using more threads.”

The course begins with hardware and performance foundations, advances through shared-memory, GPU, and distributed-memory models, and culminates in integrated workloads such as N-body. Students learn to partition work, verify correctness, analyze communication and synchronization, and tune performance.

## Why systematic learning still matters with agents

[Official OpenAI documentation](https://developers.openai.com/) says Codex can understand codebases, build and test features, fix bugs, and review changes. This reduces the cost of API lookup, scaffolding, candidate implementations, and basic tests, but it does not automatically provide:

- a correct dependence graph or serial lower bound for the real problem;
- complete checks for races, deadlocks, message order, and floating-point nondeterminism;
- a performance model for caches, NUMA, GPU memory, networks, and imbalance;
- correctness, profiler, and scaling evidence from actual target hardware;
- final engineering judgment about cost, maintainability, portability, and risk.

The outcome therefore rises from “write parallel code” to “propose, falsify, revise, and defend a parallel solution.”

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

## Distinctive pedagogy

1. **Problem and prediction before API:** draw dependence/communication and predict bottlenecks before selecting OpenMP, CUDA, or MPI;
2. **Counterexample-driven understanding:** uneven sizes, schedule perturbation, reordered messages, and extremes attack misconceptions;
3. **Correctness gate before performance gate:** speedup of a wrong program is never mastery;
4. **Controlled alternatives:** serial, naive parallel, optimized parallel, and cross-model designs share one evidence protocol;
5. **Explain-back and transfer:** students explain generated code, failures, and curves, then rebuild the method on unfamiliar work;
6. **Visible fading scaffolds:** support moves from worked demonstration to goals, resources, and safety boundaries only.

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

### AI_Tutoring learning mechanism

| Stage | Learner responsibility | Tutor support | Progression evidence |
|---|---|---|---|
| D0 Diagnose | Explain terms and predict behavior | Worked examples and immediate correction | Prerequisite classification and explain-back |
| D1 Guided reproduction | Run and explain a minimal program | Steps, partial code, oracle | Correct rerun, boundary checks, explanation |
| D2 Guided application | Handle one meaningful variation | Interfaces, milestones, verification list | Independent success on new input/size |
| D3 Independent analysis | Select, diagnose, and compare | Socratic questions, counterexamples, evidence gaps | Alternatives, profiler/logs, reproduction |
| D4 Evaluation | Resolve conflict, anomaly, and trade-off | Review questions and stop conditions | Scaling, OOD/risk, defended choice |
| D5 Creation/transfer | Rebuild on an unfamiliar workload | Resources, safety, and review boundaries only | Reproducible creation, defense, validity limits |

Hints follow a budget: L0 Socratic question, L1 evidence gap, L2 method suggestion, and L3 partial example from a different problem. The learner submits an attempt before core hints; the ceiling escalates to teacher/TA rather than releasing an answer. Mastery advances only with explainable execution, verification, measurement, counterexample, and transfer evidence—not chat count, code volume, or model confidence.

## Prerequisites and environment

- C/C++, command-line, Git, and basic Linux proficiency;
- foundations in data structures, algorithms, computer organization, or operating systems;
- ability to read English technical documentation and record an experiment;
- approved local or cloud GPU/MPI resources may be used, but simulated results must never be presented as real hardware measurements.

</div>
