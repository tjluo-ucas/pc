---
title: "并行模型"
description: "体系结构、OpenMP、CUDA、MPI、性能工程与综合开发知识地图。"
lang: zh-CN
translation_url: /en/lectures/
permalink: /lectures/
page_key: lectures
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Knowledge map</p><h1>体系结构、模型与性能证据</h1><p>课程不把 API 记忆当作掌握，而要求解释并行语义、预测失败路径并验证性能模型。</p></div></section>
<div class="content-shell" markdown="1">

## 0. 学科核心：并行是一项受约束的系统设计

并行计算包含四个不可拆开的动作：**分解问题、并发执行、协调状态、证明收益**。只写出能启动多个线程、Kernel或Rank的程序，最多证明使用了并行机制；只有输出正确、并发安全、端到端更优且扩展性解释成立，才证明解决了并行计算问题。

## 1. 体系结构与性能基础

- 共享内存、分布式内存、SIMD/MIMD、进程和线程；
- 缓存、局部性、一致性、互联网络和通信成本；
- 任务/数据划分、依赖图、负载均衡和自动并行化边界；
- (T_p)、Speedup、Efficiency、Amdahl 定律、Strong/Weak Scaling。

## 2. OpenMP：共享内存并行

重点不是添加一个 `parallel for`，而是识别共享/私有状态、规约语义、调度代价和同步边界。学生需要比较 static/dynamic/guided 调度，使用 atomic/critical/lock/task，并诊断 Race、依赖、缓存一致性和伪共享。

## 3. CUDA：大规模线程与内存层次

理解 Host/Device 协作、Grid/Block/Warp、Kernel、同步和错误检查。性能分析必须区分 Kernel-only 与端到端时间，比较 Global/Shared/Constant 等内存行为、合并访问、分支发散、Block 配置和数据传输。

## 4. MPI：消息传递

从 Rank、点对点与消息匹配进入 Reduce/Gather/Scatter/Broadcast 等集合通信，再学习派生数据类型、非阻塞通信和完成性。通过 timeout、调用顺序与消息图诊断 Deadlock，并建立延迟/带宽通信成本模型。

## 5. 循环、任务图与综合开发

分析循环相关性、粒度、局部性和关键路径；对排序、直方图、数值积分、线性代数和 N-body 等工作负载提出多个划分策略。D4/D5 阶段要求跨 OpenMP/CUDA/MPI 比较适用边界，而非宣称某一模型永远更快。

## 6. 可复现性能工程

性能实验的最低记录：

```text
hardware_fingerprint + OS/compiler/driver/library versions
source hash + build flags + binding/affinity
input + random seed + warm-up + repetitions
raw samples + statistic + correctness result
```

一次计时、截图或缺少环境的图表都不是正式 Mastery Evidence。

## 7. Codex协作与人类判断边界

Codex适合调查代码、生成候选划分、补充错误检查、运行脚本、比较Diff和整理实验记录。学生仍需独立回答：

- 为什么这部分可并行，依赖关系是否完整？
- Oracle为何可信，容差与非确定性如何处理？
- 哪个时间口径与资源预算对应真实目标？
- 观测到的瓶颈来自算法、实现、系统还是测量方法？
- 换硬件、规模和输入后，结论为何仍成立或为何失效？

Agent输出属于**待验证假设**。只有真实编译运行、确定性/统计检查、Profiler、Scaling和Explain-back才能把它升级为课程证据。
</div>
