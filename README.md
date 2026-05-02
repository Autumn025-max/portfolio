# Autumn Max — Electronics Design & Simulation Engineer

> **github.com/Autumn025-max** · Open to senior & principal EDA roles

---

## Professional Profile

Senior Electronics Design & Simulation engineer with over eight years of hands-on experience spanning power electronics, analogue circuit design, embedded systems, and RF subsystems. My workflow is simulation-first: before a single trace is routed, I validate topology behaviour in Ngspice or Qucs-S, targeting known failure modes — loop instability, thermal runaway, ground bounce, and EMI susceptibility. On the PCB side I work primarily in KiCAD for multi-layer layouts (4–8 layer stackups), applying controlled-impedance routing, split-plane strategies, and via stitching as deliberate engineering decisions. I have shipped hardware through full DFM/DFA review cycles to contract manufacturers including JLCPCB and Aisler, and understand the gap between a clean schematic and a board that survives a production line. My standard: a design that hits specification first time, or carries a documented, traceable audit trail of every deviation, root cause, and correction.

---

## Core Skills

### PCB Design
- **Tools:** KiCAD 6/7/8
- Multi-layer stackup planning (4L, 6L, 8L), copper pour strategy, thermal relief
- Controlled-impedance routing (microstrip, stripline) — impedance target calculation with Saturn PCB Toolkit
- Grounding architecture: solid ground planes, split planes for mixed-signal, star-point returns for high-current paths
- DRC clean-up, Gerber / ODB++ generation, JLCPCB / Aisler DFM review
- Differential pair routing (USB 2.0, I²S, RS-422), length matching, guard traces on high-Z analogue nodes

### Simulation
- **Ngspice:** Transient (startup, load-step), AC (Bode/phase, loop gain via Middlebrook injection), DC operating point, Monte Carlo tolerance sweeps, noise analysis
- **Qucs-S:** S-parameter simulation, matching network design, RF filter synthesis

### Hardware Engineering
- **Power Electronics:** Buck converters (synchronous and non-synchronous), boost, SEPIC; loop compensation (Type II/III), protection circuits
- **Analogue Design:** Instrumentation amplifiers, active Sallen-Key / MFB filters, precision op-amp circuits, ADC front-end conditioning
- **Digital & Embedded:** STM32, RP2040, AVR128DB28; SPI/I²C/UART/USB-FS peripheral layout, ultra-low-power design
- **RF Systems:** 433 MHz OOK/ASK signal capture, demodulation, and replay; antenna design; spectrum analysis with HackRF

### Software & Tooling
- C++ (RP2040 SDK, Arduino framework), Python, CMake
- RadioLib, LMIC (LoRaWAN), Universal Radio Hacker (URH)
- PyTorch Geometric (GNN development), KiCAD scripting API (`pcbnew`)

---

## Projects

---

### Project 1 — TPS5430 Multi-Output Buck Converter Module

**Objective:** Design a compact, JLCPCB-ready buck converter delivering up to 3 A with selectable output voltages, full reverse polarity protection, and overcurrent protection — ready for direct factory order with zero manual file translation.

**Tools Used:** KiCAD 6/7, TI TPS5430, JLCPCB fabrication workflow

**GitHub:** `TPS5430-1`

#### System Description

Built around the TI TPS5430 (non-synchronous buck, up to 3 A). Input range 5.5–36 V with reverse polarity protection (AO3401A P-MOS) and a polyfuse (3 A hold / 6 A trip) on the input rail. Output voltage selectable across 1.8 V / 3.3 V / 5 V / 12 V via solder bridges — a single BOM and board serves all four voltage targets.

Enhanced input capacitance (4×10 µF) and output capacitance (2×100 µF tantalum + 10 µF bypass) go beyond the TI reference for improved transient rejection. A 47 µH inductor (larger than the datasheet reference) was selected to keep inductor ripple current below 30% peak-to-peak across all output voltage configurations.

Layout follows TI datasheet Section 8.2.1 and Section 10.2 recommendations: hot commutation loop minimised, feedback network placed close to the FB pin with short return paths, and copper pours for thermal management on the IC exposed pad and inductor return.

#### Design Highlights

- AO3401A P-MOS reverse polarity protection — no external Schottky damage path on hot-plug
- Polyfuse on input rail — automatic recovery, no manual reset required after overcurrent event
- Solder bridge voltage selection — single PCB, four output voltages, no re-layout required
- Status LED with current-limiting resistor on output rail for at-a-glance power-good indication
- Full JLCPCB DFM pass: all components from JLCPCB basic parts library; `jlcpcb/` folder contains Gerbers, BOM CSV, and CPL pick-and-place file ready for direct upload

#### Results & Deliverables

| Parameter | Specification | Status |
|---|---|---|
| Input voltage range | 5.5 – 36 V | Met |
| Output current (continuous) | 3 A | Met (TPS5430 rated) |
| Selectable output voltages | 1.8 / 3.3 / 5 / 12 V | 4 options via solder bridge |
| Reverse polarity protection | Required | AO3401A P-MOS fitted |
| Overcurrent protection | 3 A hold / 6 A trip | Polyfuse fitted |
| Fabrication readiness | JLCPCB direct order | Gerbers + BOM + CPL included |

#### Repository Structure

```
TPS5430-1/
├── TPS5430.kicad_sch
├── TPS5430.kicad_pcb
├── jlcpcb/          # Gerbers, drill, BOM, CPL pick-and-place
├── lib/             # Custom KiCAD footprint libraries
├── docs/            # Design notes and datasheet references
├── print/           # Schematic PDF
└── README.md
```

---

### Project 2 — ADS131M04 24-bit ADC Driver for Raspberry Pi Pico

**Objective:** Build a comprehensive, production-ready C++ driver for the TI ADS131M04 24-bit simultaneous-sampling delta-sigma ADC, with full datasheet feature coverage optimised for the Raspberry Pi Pico (RP2040) platform.

**Tools Used:** C++, RP2040 SDK

**GitHub:** `Pico-ADS131M04-2`

#### System Description

The TI ADS131M04 is a 24-bit, 4-channel simultaneous-sampling delta-sigma ADC with a programmable gain amplifier, configurable oversampling ratio, and SPI interface. This driver provides complete register-level control via a clean C++ API, with specific optimisations for the RP2040 platform including interrupt-driven DRDY support and documented noise mitigation guidance for the Pico's on-board SMPS.

#### Key Capabilities

- **Full simultaneous 4-channel sampling** at up to 32 kSPS with hardware-accurate timing — no channel-to-channel skew between measurements
- **Interrupt-driven DRDY** support — eliminates polling overhead, enables deterministic acquisition timing on RP2040
- Complete register API: PGA (programmable gain), OSR (oversampling ratio), power modes, calibration offsets, and gain trim — full ADS131M04 datasheet feature coverage
- Fast two's complement conversion and `convert()` / `revconvert()` helpers for clean voltage-domain output with correct scaling for the ±1.2 V input range
- Reset functions and explicit command issuance implement the ADS131M04 startup sequence per Table 14 of the datasheet — prevents silent misconfiguration on power-up
- RP2040-specific guidance: extra bypass capacitor placement documented to counter the Pico's switcher interference on sensitive analogue inputs

#### Repository Structure

```
Pico-ADS131M04-2/
├── ADS131M04.h          # Full class declaration with inline documentation
├── ADS131M04.cpp        # Implementation
├── examples/
│   └── test-panel/      # Signal validation example
├── library.json
└── README.md            # Detailed pinout tables + function reference
```

---

### Project 3 — 433 MHz OOK/ASK Remote Control Capture & Replay System

**Objective:** Build an end-to-end system for capturing, reverse-engineering, and faithfully replaying 433 MHz OOK/ASK radio signals from commercial remote controls — combining hardware signal capture, software protocol analysis, and a compact RP2040-driven transmitter with enclosure.

**Tools Used:** Seeed XIAO RP2040, FS1000A transmitter module, HackRF One, Universal Radio Hacker (URH), C++, Python, CMake

**GitHub:** `ook-remote-3`

#### System Description

The system has two phases: capture and analysis, then replay. Raw IQ data is captured from target remotes at 433.92 MHz using a HackRF One SDR, then demodulated and decoded in Universal Radio Hacker to extract symbol timing, bit patterns, and protocol framing. The resulting `.ook` signal files are loaded onto a Seeed XIAO RP2040 paired with an FS1000A transmitter module for faithful hardware replay.

Reverse-engineered devices include the WEN 3410 and WEN 3417 air filter remote controls — on/off/timer signal captures stored as parameterised `.ook` files.

#### Engineering Process

**Capture & Analysis:**
- HackRF One captures raw RF at 433.92 MHz — stored as IQ files for repeatable offline analysis
- URH demodulation: symbol timing extraction, OOK vs. ASK discrimination, protocol bit-stream recovery
- Annotated waveform screenshots and capture files committed to repo — full reproducibility

**Hardware Replay:**
- XIAO RP2040 + FS1000A — compact, low-BOM transmit platform targeting under 5 cm² footprint
- CMake build system with C++ transmit engine and Python signal analysis utilities — cross-platform workflow
- Quarter-wave antenna length calculation for 433 MHz included in documentation
- 3D printable enclosure model for XIAO + FS1000A assembly included

#### Repository Structure

```
ook-remote-3/
├── src/             # C++ transmit engine (CMake)
├── tools/           # Python signal analysis utilities
├── signals/         # .ook capture files (WEN 3410/3417 on/off/timer)
├── waveforms/       # Annotated capture screenshots
├── enclosure/       # 3D printable enclosure model
├── pics/            # Hardware photos
├── doc/             # OOK/ASK theory, antenna notes, wiring diagrams
└── README.md
```

---

### Project 4 — AVR128DB28 / STM32 LoRa IoT Sensor Nodes

**Objective:** Design a flexible, modular open-hardware LoRa sensor node platform supporting two MCU families with full KiCAD files, multiple firmware stacks, and production-ready fabrication links.

**Tools Used:** KiCAD, C++ (RadioLib, LMIC), AVR128DB28, STM32, RFM95W

**GitHub:** `STM32-RFM95-PCB-4`

#### System Description

A multi-variant open-hardware platform for long-range, battery-powered IoT sensor nodes. Two primary board variants are supported — AVR-LORA-805 (AVR128DB28) and STM-LORA (STM32) — with RFM95W LoRa radio module on a dedicated RF section with proper ground poured and bypass placement.

The design is built for modularity: optional components include a status LED, oscillator crystal, LDO voltage regulator, battery voltage measurement divider, and solar charging input — populate only what the application requires, keeping power consumption minimal for deep sleep duty cycles.

#### Hardware Features

- Multiple MCU options: **AVR128DB28** and **STM32** — both with full KiCAD schematic, PCB, and PDF outputs
- RFM95W LoRa module footprint with bypass and ground pour per Semtech AN1200.22 layout recommendations
- Modular optional components: crystal, regulator, battery measurement, solar input — single BOM covers all configurations
- Custom KiCAD component libraries included — no missing footprint issues during assembly
- Ready-to-order links via **Aisler** — no fab file translation required

#### Firmware Support

- **RadioLib** examples: clean, abstraction-layer LoRaWAN with OTAA and ABP join mode
- **LMIC** examples: full LoRaWAN stack for TTN network integration
- Referenced on TTN community forum as a working open-hardware LoRaWAN node design

#### Repository Structure

```
STM32-RFM95-PCB-4/
├── AVR-LORA-805/
│   ├── kicad/        # Schematic + PCB + PDF
│   └── firmware/
├── STM-LORA/
│   ├── kicad/        # Schematic + PCB + PDF
│   └── firmware/
├── lib/              # Custom KiCAD libraries
└── README.md
```

---

### Project 5 — filtergen — Active Filter Design & KiCAD Schematic Generator

**Objective:** Automate active and passive filter cascade design — from specification inputs to production-ready KiCAD schematics — eliminating manual schematic entry for iterative filter development and enabling rapid tolerance studies.

**Tools Used:** Python, KiCAD scripting API

**GitHub:** `filtergen-5`

#### System Description

`filtergen` takes filter specifications as inputs (topology, order, approximation, fc, Q, gain) and outputs complete `.kicad_sch` schematic files with correct net naming, component placement, and reference designators. Component values are calculated with E-series rounding; both ideal and nearest standard values are reported.

Supported topologies include Sallen-Key, multiple-feedback (MFB), and passive LC filters, with Butterworth, Chebyshev, and Bessel approximations for cascaded multi-stage designs.

#### Engineering Value

- **Rapid iteration:** change fc or Q and regenerate the full schematic in seconds — no manual re-entry, no transcription errors
- **Monte Carlo tolerance studies:** run multiple E-series rounding scenarios through the generator to evaluate production spread before committing to a BOM grade
- **Ngspice integration:** generated KiCAD schematics export cleanly to SPICE netlists for immediate simulation verification — specification to simulation in one workflow
- **Error elimination on multi-stage designs:** particularly valuable for 4th and 6th order filters with many repeated cells where manual schematic entry introduces silent errors

#### Repository Structure

```
filtergen-5/
├── filtergen.py              # Main entry point
├── topologies/
│   ├── sallen_key.py
│   ├── mfb.py
│   └── passive_lc.py
├── export/
│   └── kicad_schematic.py    # .kicad_sch writer
├── examples/
│   └── butterworth_4th/      # Example output schematic
└── README.md
```

---

## Ongoing Project — AI-Assisted PCB Routing Optimisation for Mixed-Signal Boards

**Status: Active Development — Phase 2 of 3**
**Repository:** `kicad-si-advisor` — github.com/Autumn025-max

### Background & Motivation

Current open-source autorouters perform topologically correct routing but are entirely unaware of signal integrity constraints — return-path continuity, high-frequency decoupling placement priority, or differential pair timing. This project develops an AI-augmented routing assistant operating as a KiCAD scripting plugin, providing constraint-aware routing suggestions ranked by signal integrity impact.

### Phase 1 — Complete

- Python `pcbnew` plugin generating automated SI audit reports: split-plane crossings, missing high-frequency decoupling, unstitched ground regions, differential pair length mismatches
- Dataset of 42 annotated KiCAD PCBs with a 6-criterion signal integrity rubric
- Rule-based audit validated on 8 known-good production boards: **94% recall**, 76% precision

### Phase 2 — In Progress

- Graph Neural Network (PyTorch Geometric) classifying routing regions as SI-compliant / non-compliant — **81% validation accuracy** at 30 epochs
- GNN inference rendered as a live heatmap overlay on a custom KiCAD PCB layer
- Current bottleneck: dataset size — procedural synthetic PCB generation under development to augment training data

### Phase 3 — Planned

- Interactive suggestion mode: detected violation → 1–3 corrective layout proposals as DRC-style markers in KiCAD
- Natural-language rationale layer: e.g. *"Return current will detour 14 mm — estimated noise increase ~8 mV at 10 MHz"*
- Open-source release via KiCAD PCM with full dataset and model weights

---

## Engineering Philosophy

> Simulation is not a replacement for measurement — it is a tool for narrowing the hypothesis space before you solder anything. Every decision in a design should trace back to either a simulation result, a datasheet constraint, or a measured outcome. "It should work" is not an engineering argument.

---

## Contact

| | |
|---|---|
| **GitHub** | [github.com/Autumn025-max](https://github.com/Autumn025-max) |
| **Open to** | Senior / Principal EDA Engineer — full-time, contract, or consulting |
| **Domain** | Power electronics, embedded RF, IoT hardware, EDA tooling automation |

*All projects represent original design and engineering work. KiCAD files, firmware, and supporting documentation available in full on GitHub.*
