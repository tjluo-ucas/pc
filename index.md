---
title: "课程简介"
description: "分布式与并行计算：使用 OpenMP、CUDA 与 MPI，从正确并行走向可复现加速。"
lang: zh-CN
translation_url: /en/
permalink: /
page_key: home
---

<section class="hero">
  <div class="hero-grid">
    <div>
      <p class="eyebrow">Graduate Parallel Computing · UCAS</p>
      <h1>并行计算<span>Parallel Computing</span></h1>
      <p class="lead">理解体系结构与性能边界，掌握 OpenMP、CUDA 和 MPI；先用 Oracle 证明程序正确，再用透明、可重复的实验说明加速与可扩展性。</p>
      <div class="hero-actions">
        <a class="button button-primary" href="{{ '/syllabus/' | relative_url }}">查看教学大纲</a>
        <a class="button button-secondary" href="{{ '/labs/' | relative_url }}">进入实验路线</a>
      </div>
    </div>
    <div class="orbit" aria-label="并行计算证据闭环">
      <div class="orbit-core">正确性<br>与可复现性能</div>
      <span class="orbit-node">Architecture</span>
      <span class="orbit-node">OpenMP</span>
      <span class="orbit-node">CUDA</span>
      <span class="orbit-node">MPI</span>
      <span class="orbit-node">Evidence</span>
    </div>
  </div>
</section>

<div class="stat-strip"><div class="stats">
  <div class="stat"><strong>11</strong><span>周理论与练习线</span></div>
  <div class="stat"><strong>8</strong><span>阶段实验路线</span></div>
  <div class="stat"><strong>3</strong><span>并行编程模型</span></div>
  <div class="stat"><strong>D0–D5</strong><span>渐进难度与脚手架</span></div>
</div></div>

<section class="section">
  <div class="section-head"><p class="kicker">Three models, one discipline</p><h2>模型不同，工程证据相同</h2><p>共享内存、GPU 与消息传递具有不同的执行和通信语义，但都必须通过正确性、性能和环境证据接受检验。</p></div>
  <div class="layer-grid">
    <article class="layer-card"><span class="number">01</span><h3>Architecture</h3><p>缓存、局部性、互联网络、SIMD/MIMD 与 Amdahl 上限。</p></article>
    <article class="layer-card"><span class="number">02</span><h3>OpenMP</h3><p>作用域、规约、调度、同步、任务、竞争与伪共享。</p></article>
    <article class="layer-card"><span class="number">03</span><h3>CUDA</h3><p>Grid、Block、Warp、内存层次、同步和合并访问。</p></article>
    <article class="layer-card"><span class="number">04</span><h3>MPI</h3><p>点对点、集合通信、派生类型、非阻塞通信与死锁。</p></article>
    <article class="layer-card"><span class="number">05</span><h3>Evidence</h3><p>Oracle、原始日志、硬件指纹、重复测量与 Scaling。</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Evidence before speedup</p><h2>“跑得快”不是第一个问题</h2><p>错误结果、挑选最快一次、缺少环境信息或把单节点 MPI 外推为跨节点性能，都不能构成课程证据。</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Correctness gate</span><h3>先验证结果</h3><p>以串行或小规模可信实现为 Oracle，覆盖边界、非整除规模、容差、Race 和 Deadlock。</p></article>
    <article class="info-card"><span class="tag">Measurement</span><h3>再测量性能</h3><p>保存硬件、版本、参数、输入、预热、重复次数、原始样本和统计方法。</p></article>
    <article class="info-card"><span class="tag">Scaling</span><h3>解释扩展性</h3><p>用线程/进程/规模矩阵区分 Strong Scaling、Weak Scaling、计算开销与通信瓶颈。</p></article>
    <article class="info-card"><span class="tag">Transfer</span><h3>完成跨模型迁移</h3><p>在陌生工作负载上独立选择模型、设计反例并捍卫正确性、性能和可维护性取舍。</p></article>
  </div>
</section>

<section class="section"><div class="callout"><div><h2>从可复现环境开始</h2><p>建立编译链、运行器和硬件清单，再进入 OpenMP、CUDA、MPI 与综合证据项目。</p></div><a class="button button-primary" href="{{ '/schedule/' | relative_url }}">查看学习路径</a></div></section>
