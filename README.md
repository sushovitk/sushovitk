# Sushovit Khadka

> **everything from transistors to transformers**  
> Computer Engineering at the University of Michigan — making low-level hardware (digital ICs, RTL, PCB, bare-metal embedded) for computationally heavy workflows. 

[![Portfolio](https://img.shields.io/badge/Portfolio-skhadka.dev-111111?style=flat-square)](https://www.skhadka.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sushovit--khadka-111111?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sushovit-khadka)
[![GitHub](https://img.shields.io/badge/GitHub-sushovitk-111111?style=flat-square&logo=github&logoColor=white)](https://github.com/sushovitk)
[![Résumé](https://img.shields.io/badge/R%C3%A9sum%C3%A9-Download_PDF-111111?style=flat-square)](https://www.skhadka.dev)

---

### Recruiter Brief

| Track | Focus Areas | Recent Professional Experience |
| :--- | :--- | :--- |
| **Hardware & Embedded** | `Digital ICs` · `RTL / FPGA` · `VLSI` · `PCB` · `Bare-Metal` | Autonomous navigation & sensor fusion at **RoboworkX** |
| **Software & AI** | `Agentic Workflows` · `MCP` · `PyTorch` · `Backend Systems` | Banking MCP server & agent quality gates at **JPMorgan Chase** |

---

## `01` Selected Work

#### **AltiLink: Portable PoE Switch & Field Analyzer** · `Altium` `TPS23861` `Raspberry Pi 5` `Linux Networking` `PoE` `OLED`
* **Constraint:** Construction engineers deploying IP cameras, APs, and intercoms need PoE power, real-time power diagnostics, and a working local link before building power or cabling exists.
* **Build:** 54 V custom PCB and gigabit local networking analyzer built for field validation. *(Team of 5 · Fall 2026)*

#### **Self-Balancing Robot with Computer Vision** · `C` `STM32L4R5ZI-P` `ARM Cortex-M4` `I2C` `SPI` `PWM` `PID`
* **Constraint:** An inverted pendulum has no steady-state equilibrium—the system must maintain continuous balance while simultaneously steering, tracking targets, and avoiding collisions.
* **Build:** Bare-metal firmware, sensor integration, and closed-loop PID control on STM32. *(Team of 4 · Winter 2026)*

#### **8-Bit Transistor-Level Adder / Accumulator** · `Cadence Virtuoso` `Spectre` `Logical Effort` `CMOS`
* **Constraint:** Design an 8-bit adder/accumulator at the transistor level balancing delay, area, and power under an 8 fF output load.
* **Decision:** Built a 20-transistor full adder combining pass-transistor logic, transmission gates, and CMOS inverters with shared XOR/XNOR signals and alternating carry polarity.
* **Evidence:** Achieved a **2.115 GHz** maximum simulated clock speed.

#### **Sequential Four-Function Calculator (FPGA)** · `Verilog` `ModelSim` `DE2-115 FPGA` `FSM` `Booth's Algorithm`
* **Constraint:** Perform 11-bit signed addition, subtraction, multiplication, and division on an FPGA using a single shared datapath and controller with full sign and overflow handling.

#### **Modular AutoML Pipeline & Vision Benchmarks** · `Python` `PyTorch` `scikit-learn` `XGBoost` `Optuna` `CNNs / ViTs`
* **AutoML:** Object-oriented framework featuring leak-free preprocessing, Bayesian hyperparameter search, 5-fold CV, AUROC ranking, and serialized deployment artifacts.
* **Vision:** Unified benchmarking pipeline comparing custom CNNs, transfer learning (layer-freezing sweeps), and ViT inference — achieving **0.832 test AUROC** vs. 0.7652 for the best custom CNN.

> *Full write-ups, schematics, and live demos available at [skhadka.dev](https://www.skhadka.dev).*

---

## `02` Experience

| Timeline | Role & Organization | Focus |
| :--- | :--- | :--- |
| `Sep 2026 — Present` | **Autonomous Navigation Intern** · RoboworkX Inc. *(Ann Arbor, MI)* | Embedded RADAR, LiDAR & proximity sensor integration; hybrid RRT* / D* Lite path planning for GNSS-denied navigation. |
| `Jun — Aug 2026` | **Software Engineering Program Intern** · JPMorgan Chase & Co. *(New York, NY)* | HTTP MCP server for financial data with OAuth, prompt-injection guards, user-consent barriers, and Dockerized integration gates. |
| `Sep 2025 — May 2026` | **Autonomous Driving Engineer** · Formula SAE *(Ann Arbor, MI)* | Self-supervised monocular visual odometry in PyTorch & C++ on NVIDIA Jetson using CNNs and Vision Transformers. |
| `Jun — Aug 2025` | **AI & Database Intern** · SBI Consultants, LLC *(New York, NY)* | Owned end-to-end RAG architecture (judge LLM, search agents, HITL, caching) delivered in 2 weeks; fine-tuned 1B–8B models. |
| `Jun — Aug 2024` | **Generative AI Intern & TA** · Cambio Labs *(New York, NY)* | Prototyped a generative-AI sentiment-analysis pipeline to systematically evaluate qualitative student reflections. |
| `Jun — Aug 2023` | **Information Securities Intern** · Evercore *(New York, NY)* | Automated security reporting workflows in Excel VBA supporting governance and internal access controls. |

---

## `03` Technical Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Languages** | `C / C++` `Python` `Verilog` `ARMv7-M Assembly` `LC2K Assembly` |
| **Hardware & EDA** | `Altium` `Cadence Virtuoso` `Spectre` `ModelSim` `STM32` `DE2-115 FPGA` |
| **Embedded & Systems** | `FreeRTOS` `Linux Device Drivers` `I2C / SPI / UART / Bit-Banging` `NVIDIA Jetson` `Docker` `Git` |
| **ML & AI** | `PyTorch` `scikit-learn` `XGBoost` `Optuna` `CNNs / ViTs` `RAG / LLM Agents` `Model Fine-Tuning` `MCP` |

---

## `04` Foundations

* **University of Michigan** — B.S.E. in Computer Engineering and B.S. in Mathematics *(Expected 2027)*
* **Focus:** Hardware acceleration, embedded systems, digital VLSI, autonomous perception, and production AI tooling.

<!-- Optional: Uncomment below if you want a subtle monochrome GitHub stats card that matches the minimalist aesthetic.
<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=sushovitk&show_icons=true&hide_border=true&bg_color=00000000&title_color=8b949e&text_color=8b949e&icon_color=8b949e" height="145" alt="GitHub Stats" />
</p>
-->
