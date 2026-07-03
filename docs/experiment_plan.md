# Edge LLM Hybrid Architecture Evaluation Plan

This repository explores the design space of an Analog Compute-in-Memory (CiM) co-processor for low-latency Edge LLM inference. The experiments are divided into three phases.

---

## Phase 1 - Edge Baseline Characterization

#### Objective

Determine the most representative CPU architecture for Edge LLM inference like Cortex-A720/ Cortex-X4.

#### Simulator

- gem5 Full System (FS)
- ARMv8-A ISA
- Linux Full System
- DRAMsim3 memory model
- TimingSimpleCPU / O3
- Power model for energy or we can also use McPAT (https://www.gem5.org/documentation/learning_gem5/part2/arm_power_modelling/)

#### Memory Configuration

Target memory:

- LPDDR5X-like DRAM
- DRAMsim3 timing model

Explore:

- memory capacity
- number of channels
- memory bandwidth
- DRAM timing parameters
- cache hierarchy sensitivity

#### What is DRAMsim3?
Repository: https://github.com/umd-memsys/DRAMsim3
DRAMsim3 is a cycle-accurate DRAM simulator developed by the University of Maryland. Unlike a simple fixed-latency memory model, DRAMsim3 models the internal organization and timing behavior of modern DRAM devices.

---

## Phase 2 - Architecture Exploration

#### Objective

Evaluate different heterogeneous architectures and determine the optimal mapping of LLM operations.

Evaluate:

- CPU only
- GPU only
- CPU + IMC
- CPU + GPU
- CPU + GPU + IMC

We should also study where each operation should execute.

---
## Phase 3 - State-of-the-Art Comparison

#### Objective

Compare the proposed architecture against existing heterogeneous and PIM-based accelerators.

#### Baselines

Compare with SOTA existing architecture, like:

- NeuPIMs
- AttAcc
- IANUS

Since our target is low-latency edge inference (Batch = 1), the comparison should be done for Batch = 1.

---
#### LLM Models

We should extended evaluation:

- Gemma (2B / 4B)
- TinyLlama (1.1B)
- Llama 3.2 (1B / 3B)
- OPT (125M / 350M)

---

#### Workloads

Batch size:

- BS = 1

We can sweep the contect length till 4096 like we did. Many paper only go till 2048 for edge. We also need to sweep the generation length 32-512. 

<!-- Precision:

- FP16
- Quantized (future) -->

---

#### Metrics

We should focus on following:

- Tokens/sec
- First-token latency
- Latency
- Energy/token
- Tokens/Joule
- CPU utilization
- IMC utilization
- Memory bandwidth utilization
- Execution breakdown
- Hardware utilization
---

