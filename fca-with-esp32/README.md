# FCA with ESP32: Exploring Computer Architecture
## 12 Microarchitectural Labs on the ESP32

**Academic Term:** Fall Semester 2026  
**Course Code:** ECS352 (Fundamentals of Computer Architecture)  

---

### Student Information
| Name | Roll Number | Role |
| :--- | :--- | :--- |
| **Harshitha P** | `24UG00551` | Experimentation, Analysis & Documentation |

---

### Project Overview
This repository contains the code, serial monitor outputs, observation tables, question answers, reflections, and final report for the 12 laboratory experiments of **ECS352: Fundamentals of Computer Architecture** conducted on the **ESP32** microcontroller (ESP32-D0WD-V3, Dual-Core Xtensa LX6 @ 240 MHz, 4 MB SPI Flash, 320 KB SRAM).

### List of Experiments
1. **Lab 1: Meet your board** — Processor specs, 240 MHz clock frequency, 32-bit data types, CPU cycle counter.
2. **Lab 2: Integers have edges** — 2's complement representation, integer overflow wrapping, sign extension vs zero extension.
3. **Lab 3: Floats are not real numbers** — IEEE 754 single-precision format, exponent bias 127, rounding error accumulation.
4. **Lab 4: Which end comes first?** — Physical memory byte layout, Little-Endian ordering, multi-byte integers, floats, and strings.
5. **Lab 5: Gates in software and on pins** — Bitwise logic gate synthesis, universal NAND equivalence, De Morgan's laws verification across 65,536 combinations.
6. **Lab 6: Build an adder from gates** — Half adder, full adder, 4-bit ripple-carry adder, carry propagation delay analysis.
7. **Lab 7: A tiny ALU and the cost of operations** — 8-bit ALU with status flags (Z, C, S, O), cycle cost benchmarks (int32 vs hardware single-precision FPU).
8. **Lab 8: Draw the memory map** — Memory segments: DROM, DRAM (Stack, Heap, Static/BSS), IRAM, and IROM mapped to address space.
9. **Lab 9: Watch the stack grow** — Call stack activation records (48B per frame), downward growth, maximum safe recursion depth, stack canary crash.
10. **Lab 10: Heap and fragmentation** — Dynamic memory allocation overhead (malloc header and alignment), checkerboard allocation, external fragmentation demonstration.
11. **Lab 11: What survives a reset?** — Volatile internal SRAM vs Non-Volatile Flash NVS, boot cycle persistence, write latencies.
12. **Lab 12: Two cores and the limits of parallelism** — Dual-core FreeRTOS parallel execution, Amdahl's Law validation, race conditions, spinlock synchronization.

---

### Repository Structure
```
fca-with-esp32/
├── Arduino_sketches/                       # Arduino ESP32 sketch files (.ino)
│   └── ECS352_Lab_Sketches/
│       ├── lab01/ to lab12/
├── Documentation/
│   ├── Observation_Tables/                # Completed observation table figures & screenshots
│   ├── Questions_solutions/               # Answers and solutions (LAB 1 to LAB 12)
│   └── Project_Reflections/               # Individual reflections (Harshitha P)
├── Screenshots/
│   ├── lab01/ to lab12/                   # Serial Monitor output screenshots
└── Final_Submission/
    └── ECS352_Assignment_2_Report.pdf     # Final lab report
```

---

### Hardware & Software Setup
* **Board:** ESP32 Development Board (ESP32-WROOM-32)
* **Chip:** Espressif ESP32-D0WD-V3 (Revision 301)
* **IDE:** Arduino IDE 2.3.x with Espressif Systems ESP32 Core Package
* **Language:** C
* **Baud Rate:** 115,200 baud
