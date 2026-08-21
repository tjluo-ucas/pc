---
title: "Course Overview"
description: "What parallel computing is, why it remains hard with coding agents, and how AI-Tutoring supports novice-to-expert growth."
lang: en
translation_url: /
permalink: /en/
page_key: home
---

<section class="hero">
  <div class="hero-grid">
    <div>
      <p class="eyebrow">Graduate Parallel Computing · UCAS</p>
      <h1>Parallel Computing<span>is more than<br class="mobile-break">running together</span></h1>
      <p class="lead">PC decomposes a problem into concurrently executable parts,<br class="mobile-break">coordinates multiple compute resources,<br class="mobile-break">and proves with correctness and performance evidence that parallel execution is worthwhile.<br class="mobile-break">Codex accelerates implementation and review;<br class="mobile-break">it does not replace reasoning about dependence, communication,<br class="mobile-break">synchronization, numerical error, and scalability.</p>
      <div class="hero-actions"><a class="button button-primary" href="{{ '/en/syllabus/' | relative_url }}">Explore the learning model</a><a class="button button-secondary" href="{{ '/en/labs/' | relative_url }}">Enter the evidence labs</a></div>
    </div>
    <div class="orbit" aria-label="Parallel-computing evidence loop"><div class="orbit-core">Correctness<br>before speedup</div><span class="orbit-node">Decompose</span><span class="orbit-node">Coordinate</span><span class="orbit-node">Execute</span><span class="orbit-node">Measure</span><span class="orbit-node">Explain</span></div>
  </div>
</section>

<div class="stat-strip"><div class="stats"><div class="stat"><strong>4</strong><span>decompose · execute · coordinate · prove</span></div><div class="stat"><strong>3</strong><span>OpenMP · CUDA · MPI</span></div><div class="stat"><strong>D0–D5</strong><span>diagnosis to unfamiliar transfer</span></div><div class="stat"><strong>Evidence first</strong><span>correct before fast</span></div></div></div>

<section class="section">
  <div class="section-head"><p class="kicker">Authoritative definition</p><h2>What is Parallel Computing as a discipline?</h2><p><a href="https://hpc.llnl.gov/documentation/tutorials/introduction-parallel-computing-tutorial">LLNL</a> defines the core as the simultaneous use of multiple compute resources to solve a computational problem. The <a href="https://csed.acm.org/knowledge-areas-parallel-and-distributed-computing-pd-cs2013-version/">ACM curriculum</a> adds that real speedup requires algorithmic decomposition, architecture, implementation strategy, performance analysis, and tuning.</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Decompose</span><h3>Find work that can happen together</h3><p>Expose data dependencies, task graphs, critical paths, and the irreducible serial fraction rather than mechanically splitting a loop.</p></article>
    <article class="info-card"><span class="tag">Coordinate</span><h3>Keep concurrent activity correct</h3><p>Manage shared state, message matching, synchronization, load balance, consistency, and failure. More threads do not imply a correct result.</p></article>
    <article class="info-card"><span class="tag">Map</span><h3>Map an algorithm to a machine</h3><p>Choose OpenMP, CUDA, MPI, or a hybrid according to caches, NUMA, GPU memory, network latency, and bandwidth.</p></article>
    <article class="info-card"><span class="tag">Prove value</span><h3>Show that parallelism is worthwhile</h3><p>Pass an oracle first, then report end-to-end time, overhead, strong/weak scaling, and resource cost. Using many cores does not mean faster.</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Why hard after Codex?</p><h2>Agents reduce the cost of writing code—not the difficulty of parallel reasoning</h2><p>Official OpenAI documentation says Codex can understand codebases, build and test features, fix bugs, and review changes. It is a strong generator of candidate solutions and experiments. The truth of a parallel program still lives in algorithmic semantics, a real runtime, and measurement evidence.</p></div>
  <div class="layer-grid">
    <article class="layer-card"><span class="number">01</span><h3>Hidden dependence</h3><p>Apparently independent code may couple through aliases, caches, files, random state, or message order.</p></article>
    <article class="layer-card"><span class="number">02</span><h3>Unstable failure</h3><p>Races, deadlocks, and floating-point reductions may surface only under one schedule, size, or machine.</p></article>
    <article class="layer-card"><span class="number">03</span><h3>Conditional speed</h3><p>Amdahl limits, communication, synchronization, transfers, startup, and imbalance consume theoretical parallelism.</p></article>
    <article class="layer-card"><span class="number">04</span><h3>Nonportable performance</h3><p>CPU, GPU, compiler, network, affinity, and input can move the bottleneck without changing source code.</p></article>
    <article class="layer-card"><span class="number">05</span><h3>Evidence must be real</h3><p>An agent can suggest commands and tests but cannot prove a run, device, or speedup without execution logs.</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Our pedagogy</p><h2>Predict before implementation; try to falsify before optimization</h2><p>This is neither an API crash course nor agent-delivered code. Each lab is an explainable investigation that builds transferable performance-engineering judgment.</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Problem first</span><h3>Begin with dependence and a performance hypothesis</h3><p>Before code, predict parallel work, serial limits, communication volume, correctness risks, and expected scaling.</p></article>
    <article class="info-card"><span class="tag">Counterexample</span><h3>Use minimal cases to expose misconceptions</h3><p>Uneven sizes, schedule perturbation, reordered messages, extremes, and tolerances reveal fragile assumptions.</p></article>
    <article class="info-card"><span class="tag">Evidence gate</span><h3>Correctness precedes performance</h3><p>Only after serial oracles, race/deadlock checks, raw logs, and environment fingerprints pass does a speedup curve deserve interpretation.</p></article>
    <article class="info-card"><span class="tag">Compare & transfer</span><h3>Compare designs instead of memorizing answers</h3><p>Contrast partitions, schedules, memory, and communication, then choose again on an unfamiliar workload.</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">AI-Tutoring mechanism</p><h2>Novice to expert means fading scaffolds—not ever more hints</h2><p>AI_Tutoring maintains a goal–attempt–evidence–feedback–transfer loop. Difficulty is not chapter number, code length, or chat count; it combines cognition, openness, runtime realism, uncertainty, evidence, and independence.</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">D0 · Diagnose</span><h3>Locate the actual prerequisite gap</h3><p>Concept questions, behavior prediction, and explain-back separate architecture, programming, and verification gaps.</p></article>
    <article class="info-card"><span class="tag">D1 · Reproduce</span><h3>Build the first correct mental model</h3><p>Minimal OpenMP/CUDA/MPI programs, worked demonstrations, serial oracles, and immediate correction provide a safe start.</p></article>
    <article class="info-card"><span class="tag">D2 · Apply</span><h3>Handle one meaningful variation</h3><p>Complete code fades to interfaces, milestones, and verification checklists for uneven size, scheduling, or communication variants.</p></article>
    <article class="info-card"><span class="tag">D3 · Analyze</span><h3>Diagnose and compare independently</h3><p>The tutor mainly offers Socratic questions, counterexamples, and evidence gaps while the learner selects tools and experiments.</p></article>
    <article class="info-card"><span class="tag">D4 · Evaluate</span><h3>Judge conflicting evidence</h3><p>Profiler, scaling, anomaly/OOD, approximation error, and alternative trade-offs are required; one successful run cannot advance mastery.</p></article>
    <article class="info-card"><span class="tag">D5 · Create & transfer</span><h3>Rebuild on an unfamiliar workload</h3><p>No solution path is supplied—only goals, resources, safety, and review boundaries. Learners create, validate, defend, and delimit a design.</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Tutor, not autopilot</p><h2>How AI_Tutoring helps without doing the work</h2></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Adaptive diagnosis</span><h3>Remediate the failing dimension</h3><p>Prerequisite gaps return to concepts; method gaps reduce openness; weak validation adds oracle work; weak explanation triggers counterexamples and explain-back.</p></article>
    <article class="info-card"><span class="tag">Hint budget</span><h3>Escalate support without releasing answers</h3><p>L0 question → L1 evidence gap → L2 method → L3 unrelated partial example; reaching the ceiling escalates to teacher or TA.</p></article>
    <article class="info-card"><span class="tag">Evidence engine</span><h3>Connect runtime facts to mastery</h3><p>Builds, tests, oracles, environments, raw timings, and scaling become mastery evidence. Answer-like prose cannot replace them.</p></article>
    <article class="info-card"><span class="tag">Human oversight</span><h3>People retain high-stakes decisions</h3><p>The agent cannot publish graded tasks, lift solution embargoes, skip levels, or decide final grades. Conflict and anomaly enter human review.</p></article>
  </div>
</section>

<section class="section"><div class="callout"><div><h2>Use an agent to experiment faster—not to skip the thinking</h2><p>Begin with D0 diagnosis and submit predictions, code, and evidence. The tutor responds to gaps instead of delivering the assignment.</p></div><a class="button button-primary" href="{{ '/en/schedule/' | relative_url }}">View the D0–D5 path</a></div></section>
