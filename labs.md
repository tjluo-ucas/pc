---
title: "实验实践"
description: "PC-L0至PC-L7并行计算实验、正确性Gate、性能Evidence和云端复现边界。"
lang: zh-CN
translation_url: /en/labs/
permalink: /labs/
page_key: labs
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Laboratories</p><h1>正确性 Gate 先于性能图</h1><p>每个实验都要能从干净环境复现，并保留真实环境、构建命令、原始日志、失败和统计方法。</p></div></section>
<div class="content-shell" markdown="1">

## PC-L0：环境与基线

建立 Linux/SSH、编译器、运行器和版本清单；运行最小程序并保存命令与日志。确认 `gcc/g++`、OpenMP、`nvcc`/GPU、`mpicc`/`mpirun` 的实际可用性，不根据平台名称猜测硬件。

## PC-L1–L2：OpenMP

- 入门：直方图、Monte Carlo π、排序或同类任务的作用域、规约、调度；
- 进阶：循环、归并、线性代数或 N-body 的依赖、锁、任务与伪共享；
- Evidence：串行 Oracle、边界测试、线程数/调度矩阵、Race 检查、Speedup/Efficiency。

## PC-L3–L4：CUDA

- 入门：数值积分、点积或同类 Kernel，处理非整除规模和误差容限；
- 进阶：分区、Shared Memory、同步、合并访问、排序或 N-body；
- Evidence：CPU Oracle、GPU/驱动信息、Grid/Block 配置、Kernel-only 与端到端时间、Profiler 或等价指标。

## PC-L5–L6：MPI

- 入门：直方图、π、全局和、矩阵向量或 ping-pong；
- 进阶：归并、重分布、非阻塞通信、派生类型或 N-body；
- Evidence：多进程正确性、timeout、消息/进程/规模矩阵、计算通信分解和 Scaling。

## PC-L7：综合报告

对同一工作负载比较至少两个并行方案，或把所学方法迁移到陌生工作负载。交付可复现包、原始数据、图表、失败记录、限制和口头/书面答辩。

## AI_Tutoring实验检查点

每个实验按同一闭环进行：

1. **Pre-predict**：学生先提交依赖、正确性风险、瓶颈和预期Scaling；
2. **Attempt first**：核心提示前必须有自己的代码、命令、日志或分析；
3. **Evidence diagnosis**：Tutor区分概念、实现、环境、验证和解释缺口；
4. **Bounded hint**：从追问到方法建议逐级提示，不直接释放同题完整实现；
5. **Deterministic checks**：执行编译、测试、Oracle、timeout与日志Schema检查；
6. **Explain-back**：学生解释Agent建议、采纳/拒绝理由和结果变化；
7. **Transfer probe**：用新输入、规模、调度、硬件或工作负载验证是否真正迁移。

<div class="notice"><strong>Codex使用协议</strong>可以请Agent调查、生成候选、补测试和运行脚本；必须保存AI-use record，并把每个关键建议连接到真实执行或反例。无法解释的生成代码不能通过实验Gate。</div>

## 云端 GPU/MPI 资源提示

本地缺少 `nvcc`、`nvidia-smi`、`mpicc` 或 `mpirun` 时，可考虑教师批准的云端环境：

- [Google Colab FAQ](https://research.google.com/colaboratory/faq.html)
- [Kaggle Notebooks 文档](https://www.kaggle.com/docs/notebooks)
- [Lightning AI 计费说明](https://lightning.ai/docs/overview/faq/billing)
- [NVIDIA Nsight Compute 文档](https://docs.nvidia.com/nsight-compute/)

<div class="notice"><strong>资源会变化</strong>GPU型号、配额、免费时数、Profiler权限和价格都可能变化。以运行时探测和平台最新条款为准，保护 Secret 与数据隐私；无需同时注册所有平台，也不得暗示必须付费。</div>

## 云端实验声明边界

- 用 CPU Oracle 先验证 CUDA，再分别报告 Kernel-only 和 End-to-end 时间；
- 预热并重复多次，报告中位数和离散度，不挑选最快一次；
- 免费 Notebook 中的 MPI 通常是单节点多进程，不能外推 InfiniBand/RDMA 跨节点性能；
- 多个 Rank 调用 GPU 不等于 CUDA-aware MPI 直接传 Device Buffer；
- 保存环境、GPU UUID、源码哈希、原始 JSONL 和总结，不以截图替代 Evidence。

</div>
