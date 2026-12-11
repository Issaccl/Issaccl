# Issac Lawson

> 本科｜聚焦 **CUDA 算子优化、端侧 / 边缘 AI 推理部署、MCU 异构内存调度**
> C / C++ 为主 · OpenVela / NuttX 嵌入式开发 · 2027.01 起可全职实习 6 个月

## 🎯 技术方向

- **GPU**：CUDA 内核开发、性能剖析（Nsight Compute / cudaEvent）、GEMM 与归约算子优化、PyTorch C++ 扩展封装
- **端侧 AI**：INT8 手写算子、模型量化与掉点归因、SRAM / PSRAM 内存调度与性能标定
- **嵌入式**：OpenVela（NuttX）驱动开发、ESP32-S3 / SF32LB52 板级适配、DMA、缓存一致性调试

## 📦 核心项目

### 1. CUDA GEMM 多级优化 & 树形归约算子

**痛点**：大模型推理中 GEMM 是性能热点，朴素内核受显存带宽约束，硬件利用率低。

- 从零实现多级优化内核：分块策略、寄存器复用、向量化访问；用 Nsight Compute 定位 Bank Conflict，以 padding 缓解
- 4096×4096 单精度达 cuBLAS 的 **70%**，加速 **28×**；树形归约较 `atomicAdd` 提速 **45×**
- 封装为 PyTorch C++ 扩展，附 benchmark 复现脚本，可接入推理链路
- 🔗 [代码仓库](https://github.com/Issaccl/cuda-kernel-bench)

### 2. ESP32-S3 PSRAM 溢出代价标定与部署判据

**痛点**：MCU 级设备 SRAM 极紧张，大模型推理频繁触发 PSRAM 溢出；行业缺实测代价，难以做部署内存决策。

- 手写 INT8 算子，多变量析因实验，量化溢出带来的性能惩罚，权衡 SRAM 占用与推理延迟
- 推翻"溢出代价与数据大小线性相关"的通行假设——惩罚由内核决定，不由字节数决定
- 输出可落地部署判据，指导权重 / 激活分层放置
- 🔗 实测数据：论文录用后开源（实测与未验证部分分开标注）

### 3. TinyMind-Audio｜OpenVela 新硬件板级完整移植

**痛点**：SF32LB52 不在 OpenVela 官方 Agent 支持列表，缺少驱动、网络、音频通路。

- 完成板级适配，成为 OpenVela 官方**第 4 块、ARMv8-M 首块**支持开发板
- 解决无网卡 PPP 网络适配、D-Cache 一致性、音频驱动开发等底层问题
- 连续采集 overruns=0，文本对话链路完整跑通；2026 openvela AI 硬件开发者大赛完赛作品
- 🔗 [适配代码](https://github.com/Issaccl/contest2026_434_TinyMind)

## 📄 简历

- 📎 简历：邮件索取（issacclcc@gmail.com）

## 📫 联系

- Email: issacclcc@gmail.com
