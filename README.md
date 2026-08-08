# [Research Notes] Embedded & Intermittent AI Systems

> **Repository Scope:** Academic Summaries, Literature Reviews & Presentation Materials
> **Topics:** Microcontroller (MCU) Deep Learning, TinyML Acceleration, Intermittent Runtimes, Energy-Aware Scheduling

---

## Overview

This repository acts as an academic knowledge base containing presentation decks, poster materials, and structured literature notes on energy-aware artificial intelligence, ultra-low-power microcontrollers (MCUs), and intermittent computing runtimes.

---

## Presentation Inventory & File Summary

Below is the complete index of presentation files alongside detailed summaries of the core concepts covered in each document:

### 1. `presentations/2026-01-01-mcunet-tiny-deep-learning.pptx` (Slide Deck)
* **Focus Area:** System–Algorithm Co-Design for MCUs
* **Document Summary:** Examines MCUNet (Lin et al., NeurIPS 2020), which enables ImageNet-scale deep learning on resource-constrained microcontrollers[cite: 9]. It addresses MCU limitations (SRAM <100 KB, Flash <1 MB) by focusing on activation memory reduction rather than FLOP count alone[cite: 9]. Key elements include **TinyNAS** (a two-stage memory-aware search optimizing width multipliers and resolutions before searching) and **TinyEngine** (an inference runtime that eliminates dynamic interpreter overhead, generating direct C code with operator fusion, loop unrolling, and loop tiling)[cite: 9].
* **Detailed Notes:** [`docs/literature-reviews/mcunet-tiny-deep-learning.md`](docs/literature-reviews/mcunet-tiny-deep-learning.md)

### 2. `presentations/2025-07-07-intermittent-inference-sonic-tails.pdf` (Slide Deck)
* **Focus Area:** Intermittent Execution & Loop Continuation
* **Document Summary:** Analyzes specialized execution frameworks including SONIC, TAILS, and GENESIS designed for intermittent computing under unstable power. It covers loop continuation techniques, memory double-buffering, and hardware-software interaction strategies to eliminate full-system checkpointing overhead across frequent power supply interruptions.
* **Detailed Notes:** [`docs/literature-reviews/intermittent-inference-sonic-tails.md`](docs/literature-reviews/intermittent-inference-sonic-tails.md)

### 3. `presentations/2025-07-24-hybrid-power-recovery-rollswitch.pdf` (Slide Deck)
* **Focus Area:** Crash Recovery & State Preservation
* **Document Summary:** Focuses on the RollSwitch framework for hybrid crash recovery in intermittent edge devices. It evaluates dynamic switching between cycle-level roll-forward execution utilizing Non-Volatile Flip-Flops (NVFF) and rollback execution via Task-based Store Buffer checkpointing (TCCP) to maintain memory consistency across power failures.
* **Detailed Notes:** [`docs/literature-reviews/hybrid-power-recovery-rollswitch.md`](docs/literature-reviews/hybrid-power-recovery-rollswitch.md)

### 4. `presentations/2025-09-01-energy-aware-scheduling-quetzal.pdf` (Academic Poster)
* **Focus Area:** Predictive Energy Management & Queue Modeling
* **Document Summary:** Presents an academic poster detailing the Quetzal energy-aware scheduler. It explores dynamic input buffer overflow (IBO) prediction using Little's Law, real-time energy harvesting estimation, dynamic task quality degradation, and hardware-assisted ADC tracking to balance workload execution with available energy.
* **Detailed Notes:** [`docs/literature-reviews/energy-aware-scheduling-quetzal.md`](docs/literature-reviews/energy-aware-scheduling-quetzal.md)

### 5. `presentations/research-notes-energy-harvesting.pdf` (Presentation Document)
* **Focus Area:** Energy Harvesting Synthesis & Literature Review
* **Document Summary:** A literature synthesis slide document covering foundational concepts in energy harvesting IoT nodes. It synthesizes architectural models, power-state switching overheads, dynamic task prioritization, and trade-offs between local execution latency and energy prediction models.
* **Detailed Notes:** [`docs/literature-reviews/research-notes-energy-harvesting.md`](docs/literature-reviews/research-notes-energy-harvesting.md)

---

## Index Table

| Presentation File | Material Type | Primary Research Focus | Corresponding Note |
| :--- | :--- | :--- | :--- |
| `2026-01-01-mcunet-tiny-deep-learning.pptx`[cite: 9] | Slide Deck | System–Algorithm Co-Design (TinyNAS, TinyEngine)[cite: 9] | [`mcunet-tiny-deep-learning.md`](docs/literature-reviews/mcunet-tiny-deep-learning.md) |
| `2025-07-07-intermittent-inference-sonic-tails.pdf` | Slide Deck | Intermittent Inference & Double-Buffering | [`intermittent-inference-sonic-tails.md`](docs/literature-reviews/intermittent-inference-sonic-tails.md) |
| `2025-07-24-hybrid-power-recovery-rollswitch.pdf` | Slide Deck | Dual-Mode Crash Recovery (NVFF vs. TCCP) | [`hybrid-power-recovery-rollswitch.md`](docs/literature-reviews/hybrid-power-recovery-rollswitch.md) |
| `2025-09-01-energy-aware-scheduling-quetzal.pdf` | Academic Poster | Predictive Scheduling & Queue Overflow Modeling | [`energy-aware-scheduling-quetzal.md`](docs/literature-reviews/energy-aware-scheduling-quetzal.md) |
| `research-notes-energy-harvesting.pdf` | Presentation Deck | Energy Harvesting Frameworks & Trade-offs | [`research-notes-energy-harvesting.md`](docs/literature-reviews/research-notes-energy-harvesting.md) |

---

## License
[MIT](LICENSE)
