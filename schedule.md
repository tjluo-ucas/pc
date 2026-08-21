---
title: "课程安排"
description: "11周并行计算理论与练习路径，以及8阶段实验路线。"
lang: zh-CN
translation_url: /en/schedule/
permalink: /schedule/
page_key: schedule
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Course schedule</p><h1>十一周理论线，八阶段实验线</h1><p>周次是内容依赖基线；具体日历及理论/实验并行方式由当学期教师确认。</p></div></section>
<div class="content-shell" markdown="1">

## 理论与练习线

| 周 | 主题 | 可观察成果 | 难度 |
|---:|---|---|---|
| 1 | 必要性、体系结构、缓存、共享/分布式内存、SIMD/MIMD | 分类架构并解释局部性 | D0–D1 |
| 2 | 互联网络、编程模型、死锁与一致性 | 比较互联并识别风险 | D1–D2 |
| 3 | 性能分析与并行设计 | 计算 Speedup/Efficiency，解释 Amdahl 上限 | D2 |
| 4 | OpenMP I | 使用 parallel、作用域、规约和基本任务划分 | D1–D2 |
| 5 | OpenMP II | 比较调度，使用同步并诊断伪共享 | D2–D3 |
| 6 | CUDA I | 编写 Kernel，解释线程层次与 CPU/GPU 协作 | D1–D2 |
| 7 | CUDA II | 分析内存层次、同步、局部性和时间 | D2–D3 |
| 8 | MPI I | 使用 Send/Recv 与主要集合通信 | D1–D2 |
| 9 | MPI II | 使用派生类型和非阻塞通信，避免死锁 | D2–D3 |
| 10 | 循环相关、局部性与任务图 | 依据依赖和复杂度变换与划分任务 | D3–D4 |
| 11 | 并行程序开发与 N-body | 设计并比较 OpenMP/CUDA/MPI 方案 | D4–D5 |

## 八阶段实验线

| 阶段 | 建议安排 | 核心 Gate |
|---|---:|---|
| PC-L0 环境 | 1周 | 编译链、运行器、硬件版本和最小程序 |
| PC-L1 OpenMP 入门 | 1周 | 串行 Oracle、作用域/规约、线程矩阵 |
| PC-L2 OpenMP 调优 | 1周 | Race 检查、任务/锁/伪共享与性能对照 |
| PC-L3 CUDA 入门 | 1周 | CPU Oracle、容差、Grid/Block 与 GPU 日志 |
| PC-L4 CUDA 调优 | 1周 | 内存/同步/配置矩阵和 Profiler 证据 |
| PC-L5 MPI 入门 | 1周 | 多进程正确性、消息/进程矩阵和时间 |
| PC-L6 MPI 进阶 | 1周 | Deadlock timeout、通信模型和 Scaling |
| PC-L7 综合报告 | 1周 | 可复现包、限制、跨方案比较和答辩 |

## 每周学习循环

1. 预习体系结构、语义或性能模型；
2. 完成约5分钟课堂周测；
3. 提交3道练习的已有推理；
4. 根据 Rubric 获得知识缺口反馈和最小 Hint；
5. 实现实验并先过正确性 Gate；
6. 运行性能矩阵，保存原始数据；
7. 解释失败、反例、瓶颈与下一次修改。

<div class="notice"><strong>日历边界</strong>理论11周和实验8阶段若完全串行为19周。短学期必须公布经教师批准的重叠、合并或删选方案。</div>
</div>
