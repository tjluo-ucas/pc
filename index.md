---
title: "课程简介"
description: "并行计算是什么、Agent时代为何仍然困难，以及AI-Tutoring如何支持从零基础到专家迁移。"
lang: zh-CN
translation_url: /en/
permalink: /
page_key: home
---

<section class="hero">
  <div class="hero-grid">
    <div>
      <p class="eyebrow">Graduate Parallel Computing · UCAS</p>
      <h1>并行计算<span>不只是<br class="mobile-break">同时运行</span></h1>
      <p class="lead">PC 是把问题分解为可并发执行的部分，<br class="mobile-break">协调多个计算资源，<br class="mobile-break">并以正确性与性能证据证明这种并行值得。<br class="mobile-break">Codex能加速实现与检查，<br class="mobile-break">但不能替学习者理解依赖、通信、同步、<br class="mobile-break">数值误差和扩展性。</p>
      <div class="hero-actions">
        <a class="button button-primary" href="{{ '/syllabus/' | relative_url }}">了解课程方法</a>
        <a class="button button-secondary" href="{{ '/labs/' | relative_url }}">进入证据实验</a>
      </div>
    </div>
    <div class="orbit" aria-label="并行计算证据闭环">
      <div class="orbit-core">Correctness<br>before speedup</div>
      <span class="orbit-node">Decompose</span>
      <span class="orbit-node">Coordinate</span>
      <span class="orbit-node">Execute</span>
      <span class="orbit-node">Measure</span>
      <span class="orbit-node">Explain</span>
    </div>
  </div>
</section>

<div class="stat-strip"><div class="stats">
  <div class="stat"><strong>4</strong><span>分解·并发·协调·证据</span></div>
  <div class="stat"><strong>3</strong><span>OpenMP·CUDA·MPI</span></div>
  <div class="stat"><strong>D0–D5</strong><span>从诊断到陌生迁移</span></div>
  <div class="stat"><strong>Evidence first</strong><span>正确后才讨论加速</span></div>
</div></div>

<section class="section">
  <div class="section-head"><p class="kicker">Authoritative definition</p><h2>学科中的 Parallel Computing 是什么？</h2><p><a href="https://hpc.llnl.gov/documentation/tutorials/introduction-parallel-computing-tutorial">LLNL</a>将其概括为同时使用多个计算资源解决一个计算问题；<a href="https://csed.acm.org/knowledge-areas-parallel-and-distributed-computing-pd-cs2013-version/">ACM课程体系</a>强调，获得真实加速还需要理解算法分解、体系结构、实现策略与性能分析。</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Decompose</span><h3>找出可以同时做的工作</h3><p>识别数据依赖、任务图、关键路径与不可并行的串行部分；不是把循环机械切成多份。</p></article>
    <article class="info-card"><span class="tag">Coordinate</span><h3>让并发活动保持正确</h3><p>管理共享状态、消息匹配、同步、负载均衡、内存一致性和失败；更多线程不会自动产生正确答案。</p></article>
    <article class="info-card"><span class="tag">Map</span><h3>把算法映射到机器</h3><p>根据缓存、NUMA、GPU内存层次、网络延迟与带宽，选择OpenMP、CUDA、MPI或混合方案。</p></article>
    <article class="info-card"><span class="tag">Prove value</span><h3>证明并行确实值得</h3><p>先通过Oracle，再报告端到端时间、开销、Strong/Weak Scaling与资源成本；“用了多核”不等于“更快”。</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Why hard after Codex?</p><h2>Agent降低了写代码的成本，却没有消除并行计算的难点</h2><p>OpenAI官方文档说明Codex可以理解代码库、构建和测试功能、修复缺陷并审查变更。它是强大的候选方案生成器与实验协作者，但并行程序的真相最终存在于算法语义、真实运行时和测量证据中。</p></div>
  <div class="layer-grid">
    <article class="layer-card"><span class="number">01</span><h3>依赖隐藏</h3><p>一段看似独立的代码可能通过别名、缓存、文件、随机状态或消息顺序发生耦合。</p></article>
    <article class="layer-card"><span class="number">02</span><h3>错误不稳定</h3><p>Race、Deadlock和浮点归约可能只在某种调度、规模或硬件上出现。</p></article>
    <article class="layer-card"><span class="number">03</span><h3>更快有条件</h3><p>Amdahl上限、通信、同步、传输、启动和负载不均会吞掉理论并行度。</p></article>
    <article class="layer-card"><span class="number">04</span><h3>性能不可照搬</h3><p>同一代码在不同CPU、GPU、编译器、网络、亲和性和输入上可能改变瓶颈。</p></article>
    <article class="layer-card"><span class="number">05</span><h3>证据必须真实</h3><p>Agent可建议命令和测试，却不能在没有执行日志时证明运行、硬件或加速比。</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Our pedagogy</p><h2>先预测，再实现；先证伪，再优化</h2><p>课程不是API速成，也不是让Agent交付代码。它把每个实验设计成一次可解释的科学调查，让学习者逐步形成能迁移的性能工程判断。</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Problem first</span><h3>从依赖图和性能假设开始</h3><p>写代码前预测可并行部分、串行瓶颈、通信量、正确性风险和期望Scaling。</p></article>
    <article class="info-card"><span class="tag">Counterexample</span><h3>用最小反例揭示误区</h3><p>非整除规模、线程扰动、消息换序、极端输入和数值容差用于主动暴露脆弱假设。</p></article>
    <article class="info-card"><span class="tag">Evidence gate</span><h3>正确性先于性能</h3><p>串行Oracle、Race/Deadlock检查、原始日志和环境指纹通过后，性能曲线才有解释资格。</p></article>
    <article class="info-card"><span class="tag">Compare & transfer</span><h3>比较方案而非背诵答案</h3><p>同一工作负载比较划分、调度、内存和通信策略，并在陌生问题中重新选择模型。</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">AI-Tutoring mechanism</p><h2>从零基础到专家，不是一路增加提示，而是逐步撤除脚手架</h2><p>AI_Tutoring维护“目标—尝试—证据—反馈—迁移”闭环。难度不由章节、代码行数或对话次数决定，而由认知操作、开放度、环境真实性、不确定性、证据要求与独立程度共同决定。</p></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">D0 · Diagnose</span><h3>发现真正的先修缺口</h3><p>用概念题、行为预测和Explain-back区分“不懂体系结构”“不会编程”和“不会验证”。</p></article>
    <article class="info-card"><span class="tag">D1 · Reproduce</span><h3>带完整示范建立第一个正确模型</h3><p>最小OpenMP/CUDA/MPI程序、分步模板、串行Oracle和即时纠错形成安全起点。</p></article>
    <article class="info-card"><span class="tag">D2 · Apply</span><h3>在一个关键变式中应用</h3><p>减少完整代码，只保留接口、里程碑和验证清单；处理非整除规模、调度或通信变式。</p></article>
    <article class="info-card"><span class="tag">D3 · Analyze</span><h3>独立诊断并比较</h3><p>Tutor主要用苏格拉底问题、反例和证据缺口提示，学生自行选择工具、定位瓶颈并完成实验。</p></article>
    <article class="info-card"><span class="tag">D4 · Evaluate</span><h3>面对冲突证据作判断</h3><p>要求Profiler、Scaling、异常/OOD、近似误差和多方案权衡；一次成功运行不能晋级。</p></article>
    <article class="info-card"><span class="tag">D5 · Create & transfer</span><h3>在陌生工作负载重建方法</h3><p>不给解法，只给目标、资源、安全和审核边界；学生创造方案、验证、答辩并说明适用范围。</p></article>
  </div>
</section>

<section class="section">
  <div class="section-head"><p class="kicker">Tutor, not autopilot</p><h2>AI_Tutoring如何帮助，又如何避免代做？</h2></div>
  <div class="card-grid">
    <article class="info-card"><span class="tag">Adaptive diagnosis</span><h3>按失败维度补救</h3><p>先修缺口回到概念；方法缺口降低开放度；验证薄弱增加Oracle练习；解释不足要求反例和Explain-back。</p></article>
    <article class="info-card"><span class="tag">Hint budget</span><h3>提示逐级而非直接答案</h3><p>L0追问 → L1指出证据缺口 → L2建议方法 → L3给非同题局部示例；达到上限转教师/TA。</p></article>
    <article class="info-card"><span class="tag">Evidence engine</span><h3>把运行事实连接到能力</h3><p>编译、测试、Oracle、环境、原始计时和Scaling成为MasteryEvidence，文字像答案不能替代证据。</p></article>
    <article class="info-card"><span class="tag">Human oversight</span><h3>教师保留高风险决定</h3><p>Agent不能自行发布正式题、解除答案保护、跨级晋升或决定最终成绩；分歧和异常进入人工复核。</p></article>
  </div>
</section>

<section class="section"><div class="callout"><div><h2>让Agent帮你更快实验，而不是更快跳过思考</h2><p>从D0诊断开始，提交你的预测、代码和证据；Tutor依据缺口给下一步，而不是替你交付答案。</p></div><a class="button button-primary" href="{{ '/schedule/' | relative_url }}">查看D0–D5学习路径</a></div></section>
