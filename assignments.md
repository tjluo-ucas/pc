---
title: "课程作业"
description: "11组递进式并行计算练习及统一提交证据要求。"
lang: zh-CN
translation_url: /en/assignments/
permalink: /assignments/
page_key: assignments
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Assignments</p><h1>从行为预测到跨模型设计</h1><p>每组练习覆盖概念解释、程序行为预测、错误诊断、性能计算和小型代码或伪代码。</p></div></section>
<div class="content-shell" markdown="1">

## 作业目录

| ID | 主题 | 主要任务 | 难度 |
|---|---|---|---|
| PC-A1 | 体系结构分类 | 从工作负载识别并行性、内存模型与局部性风险 | D0–D1 |
| PC-A2 | 互联与并发风险 | 比较拓扑，构造一致性或死锁反例 | D1–D2 |
| PC-A3 | 性能模型 | 计算 Speedup/Efficiency，分析 Amdahl 与开销 | D2 |
| PC-A4 | OpenMP 语义 | 推断变量作用域、规约和任务划分行为 | D1–D2 |
| PC-A5 | OpenMP 调优 | 比较调度/同步，定位 Race 与伪共享 | D2–D3 |
| PC-A6 | CUDA 执行模型 | 设计 Grid/Block、边界条件和 CPU Oracle | D1–D2 |
| PC-A7 | CUDA 内存与性能 | 比较内存访问、同步和端到端时间 | D2–D3 |
| PC-A8 | MPI 通信基础 | 设计点对点/集合通信并验证多进程结果 | D1–D2 |
| PC-A9 | MPI 进阶 | 诊断死锁，使用派生类型或非阻塞通信 | D2–D3 |
| PC-A10 | 循环与任务图 | 分析依赖、粒度、局部性并转换实现 | D3–D4 |
| PC-A11 | 跨模型方案 | 为陌生工作负载比较 OpenMP/CUDA/MPI | D4–D5 |

## 每周3题的结构

1. **解释/预测题**：先给出理由，再验证结果；
2. **诊断/修复题**：最小化失败，定位语义或性能原因；
3. **迁移/证据题**：改变规模、调度、硬件约束或模型，检验理解是否迁移。

## 提交要求

- 展示已有推理、假设和预期结果，不只提交最终输出；
- 代码题附构建运行命令、输入、环境及原始日志；
- 数值结果给出 Oracle 和误差容限；
- 性能题在正确性 Gate 后报告多次测量和统计量；
- 明确失败、限制和不能由当前实验支持的主张；
- 披露 AI Agent 使用及独立核验方法。

## 补救反馈

答错后依次进行：定位知识缺口 → Explain-back → 最小 Hint → 新情境变式 → 再验证。系统不会立即展示受限材料中的完整解法，也不会把“代码能够运行”直接判定为掌握。

<div class="notice"><strong>公开边界</strong>这里发布的是任务族与证据标准，不复制教材原题、教师答案、隐藏测试或完整参考实现。具体题面和截止日期由当学期课程平台发布。</div>
</div>
