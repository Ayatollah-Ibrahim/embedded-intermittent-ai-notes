# [Research Notes] Embedded & Intermittent AI Systems

> **Repository Scope:** Literature Summaries & Presentation Materials
> **Topics:** Microcontroller (MCU) Deep Learning, TinyML Acceleration, Intermittent Runtimes, Energy-Aware Scheduling

---

## Overview

This repository holds presentation decks, academic poster materials, and literature summaries focused on energy-aware artificial intelligence, ultra-low-power microcontrollers (MCUs), and intermittent computing runtimes.

---

## Document Summaries

### 1. `presentations/2026-01-01-mcunet-tiny-deep-learning.pptx` *(Slide Deck)*
* **Focus:** System–Algorithm Co-Design for MCUs
* **Summary:** Analyzes MCUNet (Lin et al., NeurIPS 2020), which enables ImageNet-scale deep learning on resource-constrained microcontrollers. Addresses MCU limitations (SRAM <100 KB, Flash <1 MB) by optimizing activation memory rather than FLOP count alone. Key elements include **TinyNAS** (a two-stage memory-aware search optimizing width multipliers and resolutions before searching) and **TinyEngine** (an inference runtime that eliminates dynamic interpreter overhead, generating direct C code with operator fusion, loop unrolling, and loop tiling).

---

### 2. `presentations/2025-07-07-intermittent-inference-sonic-tails.pdf` *(Slide Deck)*
* **Focus:** Intermittent Execution & Loop Continuation
* **Summary:** Evaluates execution frameworks (SONIC, TAILS, GENESIS) designed for intermittent computing under unstable power. Covers loop continuation techniques, memory double-buffering, and hardware-software interaction strategies to eliminate full-system checkpointing overhead across frequent power supply interruptions.

---

### 3. `presentations/2025-07-24-hybrid-power-recovery-rollswitch.pdf` *(Slide Deck)*
* **Focus:** Crash Recovery & State Preservation
* **Summary:** Details the RollSwitch framework for hybrid crash recovery in intermittent edge devices. Evaluates dynamic switching between cycle-level roll-forward execution utilizing Non-Volatile Flip-Flops (NVFF) and rollback execution via Task-based Store Buffer checkpointing (TCCP) to maintain memory consistency across power failures.

---

### 4. `presentations/2025-09-01-energy-aware-scheduling-quetzal.pdf` *(Academic Poster)*
* **Focus:** Predictive Energy Management & Queue Modeling
* **Summary:** Academic poster detailing the Quetzal energy-aware scheduler. Explores dynamic input buffer overflow (IBO) prediction using Little's Law, real-time energy harvesting estimation, dynamic task quality degradation, and hardware-assisted ADC tracking to balance workload execution with available energy.

---

### 5. `presentations/research-notes-energy-harvesting.pdf` *(Presentation Document)*
* **Focus:** Energy Harvesting Literature Synthesis
* **Summary:** Slide document synthesizing foundational concepts in energy harvesting IoT nodes. Covers architectural models, power-state switching overheads, dynamic task prioritization, and trade-offs between local execution latency and energy prediction models.

---

## Repository Index

| File | Format | Topic |
| :--- | :--- | :--- |
| `2026-01-01-mcunet-tiny-deep-learning.pptx`| Slide Deck | System–Algorithm Co-Design (TinyNAS & TinyEngine) |
| `2025-07-07-intermittent-inference-sonic-tails.pdf` | Slide Deck | Intermittent Execution & Loop Continuation |
| `2025-07-24-hybrid-power-recovery-rollswitch.pdf` | Slide Deck | Crash Recovery (NVFF vs. TCCP) |
| `2025-09-01-energy-aware-scheduling-quetzal.pdf` | Academic Poster | Predictive Scheduling & Queue Modeling |
| `research-notes-energy-harvesting.pdf` | Presentation Deck | Energy Harvesting Frameworks & Trade-offs |

---

## License
[MIT](LICENSE)
