---
title: "学习资源"
description: "并行计算工具、官方云端资源、实验记录模板和安全边界。"
lang: zh-CN
translation_url: /en/resources/
permalink: /resources/
page_key: resources
---

<section class="page-hero"><div class="page-hero-inner"><p class="eyebrow">Resources</p><h1>工具服务于证据，而不是替代证据</h1><p>选择能够运行、检查和复现实验的最小环境；平台配额和硬件能力以运行时探测为准。</p></div></section>
<div class="content-shell" markdown="1">

## 核心工具链

| 目标 | 常见工具 | 必须记录 |
|---|---|---|
| C/C++与OpenMP | GCC/Clang、构建工具、计时与Race工具 | 编译器版本、参数、线程与绑定 |
| CUDA | `nvidia-smi`、`nvcc`、CUDA Runtime | GPU/UUID、驱动、Toolkit、Grid/Block |
| MPI | Open MPI/MPICH、`mpicc`、`mpirun` | 实现版本、Rank数、绑定、单/多节点 |
| Profiling | Nsight Compute/Systems 或批准的等价工具 | 指标定义、命令、权限与采集范围 |
| 复现 | Git、Shell、JSONL/CSV、Notebook | 源码哈希、依赖、种子和原始数据 |

## 官方资源入口

- [LLNL Introduction to Parallel Computing](https://hpc.llnl.gov/documentation/tutorials/introduction-parallel-computing-tutorial)：并行计算定义、体系结构、模型、设计与性能基础；
- [ACM Parallel and Distributed Computing Knowledge Area](https://csed.acm.org/knowledge-areas-parallel-and-distributed-computing-pd-cs2013-version/)：本科核心知识、术语与能力要求；
- [Google Colab FAQ](https://research.google.com/colaboratory/faq.html)
- [Kaggle Notebooks 文档](https://www.kaggle.com/docs/notebooks)
- [Lightning AI 计费说明](https://lightning.ai/docs/overview/faq/billing)
- [NVIDIA Nsight Compute 文档](https://docs.nvidia.com/nsight-compute/)
- [OpenMP Specifications](https://www.openmp.org/specifications/)
- [MPI Forum Standards](https://www.mpi-forum.org/docs/)
- [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
- [OpenAI Developers / Codex](https://developers.openai.com/)：Codex的代码理解、构建、测试、修复和审查能力说明。

<div class="notice"><strong>阅读顺序</strong>先用LLNL/ACM建立“并行计算是什么”的学科框架，再用OpenMP、CUDA和MPI规范确认API语义，最后用Profiler和真实实验回答“为什么快或为什么不快”。Codex文档说明Agent能做什么，不构成学生程序正确或性能更好的证据。</div>

## 实验记录模板

```yaml
source_hash: "..."
hardware_fingerprint: "..."
os_compiler_driver_libraries: "..."
build_flags: "..."
threads_ranks_binding: "..."
input_seed: "..."
warmup_repetitions: "..."
correctness_oracle_tolerance: "..."
raw_samples: "results.jsonl"
statistical_summary: "median, dispersion"
known_limitations: "..."
```

## 安全与版权边界

- 不把 API Key、访问令牌、个人数据或课程受限材料写入 Notebook、日志或仓库；
- 不公开教师答案、隐藏测试和版权教材 PDF；
- 不向外部模型发送未经批准的材料；
- 云端环境结束前清理 Secret 和临时私有数据；
- 引用实际使用的软件、文档、数据和生成式 AI。

<div class="notice"><strong>核验日期</strong>学科与Codex官方入口于2026-08-21核验；云资源政策按课程规范于2026-08-20核验。配额、价格、GPU型号、文档版本和服务条款可能变化，请在实验时重新核查。</div>
</div>
