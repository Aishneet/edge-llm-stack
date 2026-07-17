# Edge LLM Hybrid Architecture Evaluation Plan

This framework defines the simulation setup for exploring an Analog Compute-in-Memory (CiM) co-processor integrated into modern edge computing environments for low-latency Large Language Model (LLM) inference. 

---

## 1. Simulation Framework & Toolchain

The evaluation utilizes a cycle-accurate Full System (FS) simulation environment to capture complete system-level execution profiles, OS overheads, and hardware co-processor communication.

*   **Simulator Core:** gem5 Full System (FS) mode supporting mixed ISA and device acceleration.
*   **Target Memory System:** System-wide LPDDR4 / LPDDR5 memory models native to gem5.
*   **Energy & Power:** Evaluated via gem5’s native ARM/x86 power modeling framework or McPAT integration to track precise dynamic and leakage profiles.

---

## 2. Host CPU Configurations

The framework evaluates four representative edge host processors across both ARM (3 configurations) and x86 (1 configuration) instruction set architectures (ISAs):

### ARM Edge Representative Subsystems
1.  **Cortex-A55 Class (Low-Power Core)**
    *   **gem5 CPU Model:** `MinorCPU` (In-Order)
    *   **Clock Frequency:** 1.5 GHz – 2.0 GHz
    *   **Pipeline Width:** 2-wide
    *   **L1 Cache:** 32KB or 64KB Instruction & Data (4-way associative, 64-byte line size)
    *   **L2 Cache (Private):** 128 KB or 256 KB (4-way associative)
    *   **L3 Cache (Shared):** 512 KB to 2 MB (8-way or 16-way associative)

2.  **Cortex-A76 Class (Performance Core)**
    *   **gem5 CPU Model:** `O3CPU` (Out-of-Order)
    *   **Clock Frequency:** 2.4 GHz to 3.0 GHz
    *   **Pipeline Width:** 4-wide
    *   **L1 Cache:** 64KB Instruction & Data (4-way set associative)
    *   **L2 Cache (Private):** 256KB or 512 KB (8-way set associative)
    *   **L3 Cache (Shared):** 1MB to 4MB (16-way set associative)

3.  **Cortex-A720 Class (Next-Gen Performance Core)**
    *   **gem5 CPU Model:** `O3CPU` (Out-of-Order)
    *   **Clock Frequency:** 1.5 GHz to 3.0 GHz
    *   **Pipeline Width:** 5-wide
    *   **L1 Cache:** 64KB Instruction & Data (8-way set associative, 64B line size)
    *   **L2 Cache (Private):** 512 KB (8-way set associative)
    *   **L3 Cache (Shared):** 2 MB to 4 MB (16-way set associative)

### x86 Edge Representative Subsystem
4.  **x86 Edge Class**
    *   **gem5 CPU Model:** `O3CPU` (Out-of-Order)
    *   **Clock Frequency:** 2.0 GHz
    *   **Pipeline Width:** 6-wide
    *   **L1 Cache:** 32 KB Instruction & Data
    *   **L2 Cache (Private):** 256 KB to 1 MB
    *   **L3 Cache (Shared):** Optional / Parameterized
