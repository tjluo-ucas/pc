---
title: "Course Overview"
description: "Parallel Computing with OpenMP, CUDA, and MPI: from correct execution to reproducible speedup."
lang: en
translation_url: /
permalink: /en/
page_key: home
---

<section class="hero">
  <div class="hero-grid">
    <div>
      <p class="eyebrow">Graduate Parallel Computing · UCAS</p>
      <h1>Parallel<span>Computing</span></h1>
      <p class="lead">Understand architectures and performance limits; program with OpenMP, CUDA, and MPI; prove correctness with an oracle before making transparent, repeatable claims about speedup and scalability.</p>
      <div class="hero-actions"><a class="button button-primary" href="{{ '/en/syllabus/' | relative_url }}">Explore the syllabus</a><a class="button button-secondary" href="{{ '/en/labs/' | relative_url }}">Enter the lab path</a></div>
    </div>
    <div class="orbit" aria-label="Parallel-computing evidence loop">
      <div class="orbit-core">Correctness<br>&amp; reproducible performance</div>
      <span class="orbit-node">Architecture</span><span class="orbit-node">OpenMP</span><span class="orbit-node">CUDA</span><span class="orbit-node">MPI</span><span class="orbit-node">Evidence</span>
    </div>
  </div>
</section>

<div class="stat-strip"><div class="stats"><div class="stat"><strong>11</strong><span>theory and practice weeks</span></div><div class="stat"><strong>8</strong><span>laboratory stages</span></div><div class="stat"><strong>3</strong><span>parallel programming models</span></div><div class="stat"><strong>D0–D5</strong><span>progressive difficulty</span></div></div></div>

<section class="section">
  <div class="section-head"><p class="kicker">Three models, one discipline</p><h2>Different models, common evidence</h2><p>Shared memory, GPUs, and message passing have different execution and communication semantics. Each must still pass correctness, measurement, and environment checks.</p></div>
  <div class="layer-grid">
    <article class="layer-card"><span class="number">01</span><h3>Architecture</h3><p>Caches, locality, interconnects, SIMD/MIMD, and Amdahl limits.</p></article>
    <article class="layer-card"><span class="number">02</span><h3>OpenMP</h3><p>Scope, reduction, scheduling, synchronization, races, and false sharing.</p></article>
    <article class="layer-card"><span class="number">03</span><h3>CUDA</h3><p>Grids, blocks, warps, memory hierarchy, synchronization, and coalescing.</p></article>
    <article class="layer-card"><span class="number">04</span><h3>MPI</h3><p>Point-to-point, collectives, derived types, nonblocking communication, and deadlock.</p></article>
    <article class="layer-card"><span class="number">05</span><h3>Evidence</h3><p>Oracles, raw logs, hardware fingerprints, repeated measurements, and scaling.</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Evidence before speedup</p><h2>“How fast?” is not the first question</h2><p>An incorrect result, a cherry-picked fastest run, missing environment details, or a single-node MPI result presented as multi-node performance is not acceptable evidence.</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Correctness gate</span><h3>Validate first</h3><p>Use a trusted serial or small-scale oracle and cover boundaries, uneven partitions, tolerances, races, and deadlocks.</p></article>
    <article class="info-card"><span class="tag">Measurement</span><h3>Measure second</h3><p>Record hardware, versions, parameters, input, warm-up, repetitions, raw samples, and statistical method.</p></article>
    <article class="info-card"><span class="tag">Scaling</span><h3>Explain scalability</h3><p>Use process/thread/size matrices to separate strong and weak scaling, computation, and communication costs.</p></article>
    <article class="info-card"><span class="tag">Transfer</span><h3>Transfer across models</h3><p>Select and defend a model for an unfamiliar workload using counterexamples and reproducible trade-off evidence.</p></article>
  </div>
</section>

<section class="section"><div class="callout"><div><h2>Start with a reproducible environment</h2><p>Establish compilers, launchers, and a hardware inventory before progressing to OpenMP, CUDA, MPI, and the evidence capstone.</p></div><a class="button button-primary" href="{{ '/en/schedule/' | relative_url }}">View the learning path</a></div></section>
