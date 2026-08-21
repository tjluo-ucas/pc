---
title: "Assignments"
description: "Eleven progressive Parallel Computing exercise sets and their common evidence requirements."
lang: en
translation_url: /assignments/
permalink: /en/assignments/
page_key: assignments
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Assignments</p><h1>From behavior prediction to cross-model design</h1><p>Each set combines concept explanation, program prediction, error diagnosis, performance analysis, and small code or pseudocode.</p></div></section>
<div class="content-shell" markdown="1">

## Assignment map

| ID | Topic | Principal task | Difficulty |
|---|---|---|---|
| PC-A1 | Architecture classification | Identify parallelism, memory model, and locality risk from a workload | D0–D1 |
| PC-A2 | Interconnect and concurrency risk | Compare topologies and construct consistency/deadlock counterexamples | D1–D2 |
| PC-A3 | Performance models | Compute speedup/efficiency and analyze Amdahl limits and overhead | D2 |
| PC-A4 | OpenMP semantics | Predict scope, reduction, and partition behavior | D1–D2 |
| PC-A5 | OpenMP tuning | Compare scheduling/synchronization and locate races/false sharing | D2–D3 |
| PC-A6 | CUDA execution | Design grid/block boundaries and a CPU oracle | D1–D2 |
| PC-A7 | CUDA memory/performance | Compare memory access, synchronization, and end-to-end time | D2–D3 |
| PC-A8 | MPI foundations | Design point-to-point/collective flows and validate multi-rank output | D1–D2 |
| PC-A9 | Advanced MPI | Diagnose deadlock and use a derived type or nonblocking communication | D2–D3 |
| PC-A10 | Loops and task graphs | Analyze dependency, granularity, locality, and transformations | D3–D4 |
| PC-A11 | Cross-model solution | Compare OpenMP/CUDA/MPI for an unfamiliar workload | D4–D5 |

## Three-exercise weekly pattern

1. **Explain/predict:** justify an expectation before checking it;
2. **Diagnose/repair:** minimize a failure and identify its semantic or performance cause;
3. **Transfer/evidence:** change scale, schedule, hardware constraint, or model and test transfer.

## Submission requirements

- show prior reasoning, assumptions, and expected results—not only final output;
- attach build/run commands, inputs, environment, and raw logs for code;
- state the oracle and numerical tolerance;
- report repeated measurements and statistics only after the correctness gate;
- identify failures, limitations, and claims unsupported by the experiment;
- disclose AI-agent use and independent verification.

## Remediation

After an error: locate the knowledge gap → explain back → receive a minimal hint → solve a new-context variant → re-verify. The system does not immediately reveal a complete protected solution and never treats “it ran” as sufficient mastery.

<div class="notice"><strong>Public boundary</strong>This page publishes task families and evidence standards, not textbook questions, instructor solutions, hidden tests, or complete reference implementations. Offering-specific prompts and deadlines appear in the approved course platform.</div>
</div>
