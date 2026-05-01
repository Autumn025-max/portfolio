# Electronics Design & Simulation Engineer — Professional Portfolio

---

## Professional Profile

I am a senior Electronics Design & Simulation (EDA) engineer with over eight years of hands-on experience spanning power electronics, analog circuit design, embedded systems, and RF subsystems. My workflow is simulation-first: before a single trace is routed, I validate topology behaviour in Ngspice or Qucs-S, targeting known failure modes — loop instability, thermal runaway, ground bounce, and EMI susceptibility. On the PCB side, I work primarily in KiCAD for multi-layer layouts (4–8 layer stackups), applying controlled impedance routing, split-plane strategies, and via stitching as deliberate engineering decisions rather than finishing steps. I have shipped hardware through full DFM/DFA review cycles to contract manufacturers and understand the difference between a schematic that simulates cleanly and one that survives a production line. My focus is on closing the loop between simulation prediction and bench measurement — designs that hit spec first time, or have a documented audit trail of why they did not and what was changed.

---

## Core Skills

### PCB Design
- **Tools:** KiCAD 7/8, LibrePCB 0.x
- Multi-layer stackup planning (4L, 6L, 8L), copper pour strategy, thermal relief configuration
- Controlled-impedance routing (microstrip, stripline) — impedance target calculation with Saturn PCB Toolkit
- Grounding architecture: solid ground planes, split planes for mixed-signal, star-point returns for high-current paths
- DRC clean-up, Gerber/ODB++ generation, fabrication/assembly design reviews (DFM/DFA)
- Differential pair routing (USB 2.0, I²S, RS-422), length matching, guard traces on high-Z analogue nodes

### Simulation
- **Ngspice:** Transient (startup, load-step), AC (Bode/phase, loop gain via Middlebrook injection), DC operating point, Monte Carlo tolerance sweeps, noise analysis
- **Qucs-S:** S-parameter simulation, matching network design, RF filter synthesis, harmonic balance for non-linear circuits
- SPICE model integration: manufacturer SPICE/LTspice models ported to Ngspice; behavioural sources for system-level modelling

### Hardware Engineering
- **Power Electronics:** Synchronous buck converters, boost, SEPIC, LDO post-regulation; loop compensation (Type II/III), phase margin verification
- **Analog Design:** Instrumentation amplifiers, active Sallen-Key / MFB filters, precision op-amp circuits, ADC front-end conditioning
- **Digital & Embedded:** STM32 (Cortex-M0+/M4), ATSAMD51, RP2040; SPI/I²C/UART/USB-FS peripheral layout, decoupling strategy per MCU datasheet
- **Signal Integrity & EMI:** Return-path analysis, high-frequency decoupling placement, ferrite bead selection, spread-spectrum clocking, common-mode choke application

---

## Projects

---

### Project 1 — 5 V / 3 A Synchronous Buck Converter with Closed-Loop Compensation

**Objective:** Design a high-efficiency synchronous buck converter delivering 3 A continuous from a 9–18 V input rail, suitable for embedded instrumentation use. Target: >90% efficiency at full load, output ripple <20 mV peak-to-peak, phase margin >45°.

**Tools Used:** KiCAD 7, Ngspice

#### System Description

The converter is built around the TPS54340 controller with an external NMOS low-side switch to reduce on-resistance versus the integrated body diode path. The power stage uses a 6.8 µH coupled inductor (Bourns SRR1260), two 100 µF POSCAP output capacitors in parallel (targeting ESR ~15 mΩ combined), and a bootstrap capacitor for high-side drive. A Type III compensator is implemented using a TL431 + optocoupler feedback path on an isolated variant of the same topology used for a secondary project.

The PCB is a 4-layer stackup: signal (top) / ground plane / power plane / signal (bottom). The high-current commutation loop (input capacitor → high-side FET → inductor → output capacitor → return) is confined to the top layer within a tight polygon, kept below 2 cm² to limit radiated EMI from the switching loop. Thermal vias (7×7 via array, 0.3 mm drill) stitch the FET thermal pad through to the inner copper flood.

#### Engineering Challenges

1. **Loop instability at light load:** Initial bench prototypes showed sustained oscillation (~180 kHz, ~100 mV amplitude) at loads below 300 mA when the converter transitioned to discontinuous conduction mode (DCM). The phase margin simulated at 52° in CCM but had not been verified for DCM.
2. **Output ripple exceeding 20 mV at high load slew rates:** 1 A/µs load steps produced 60 mV undershoot. Caused by insufficient output capacitance and a compensator crossover frequency (8 kHz) that was too slow relative to the slew.
3. **Thermal concentration on PCB:** The low-side FET (SOT-23-6) reached 94°C at 3 A in a 30°C ambient during early builds — unacceptable for a 25°C temperature rise budget.

#### Solutions Implemented

1. **DCM stability:** Ran Ngspice AC analysis with a DCM behavioural model (averaged switch model). Discovered the right-half-plane zero moved inside the loop bandwidth in DCM. Inserted a 47 pF feed-forward capacitor across the upper compensator resistor (R_COMP), which added ~15° phase boost at the crossover frequency. Re-verified phase margin: 48° CCM / 43° DCM — acceptable.
2. **Transient response:** Raised output capacitance to 3×100 µF (330 µF total) and increased crossover frequency from 8 kHz to 18 kHz by scaling compensator resistors. Confirmed via Ngspice transient sim with a behavioural current source at 1 A/µs slew; undershoot reduced to 18 mV, verified on bench with an electronic load.
3. **Thermal fix:** Switched the low-side FET to an 8-lead DFN package (Si7308DN, RDS(on) 9.4 mΩ), expanded the thermal pad polygon, and added a 6-via thermal via array. Thermal camera reading dropped to 61°C at 3 A full load.

#### Results & Performance

| Parameter | Target | Measured |
|---|---|---|
| Efficiency @ 12 V in, 5 V/3 A out | >90% | 91.4% |
| Output ripple (steady state) | <20 mV p-p | 14 mV p-p |
| Load step undershoot (1 A/µs) | <30 mV | 18 mV |
| Phase margin (CCM) | >45° | 48° |
| FET temperature @ 3 A, 30°C amb. | <65°C | 61°C |
| PCB area | <25 cm² | 18.4 cm² |

#### GitHub-Style Summary

```
tps54340-sync-buck/
├── kicad/          # Schematic + 4-layer PCB layout, DRC clean
├── sim/            # Ngspice netlist (AC, transient, load-step sweep)
├── fab/            # Gerbers, drill file, BOM, pick-and-place CSV
├── docs/           # Compensator design notes, thermal analysis report
└── README.md
```

**Key improvements over reference design:** Migrated to DFN low-side FET (+15% thermal headroom), raised crossover 2.25× (10 mV improvement in transient), added DCM phase-boost cap (prevents light-load oscillation absent from TI EVM).

---

### Project 2 — Four-Channel 24-Bit ADC Front-End Conditioning Board

**Objective:** Design a precision analogue front-end PCB that conditions four independent ±10 V industrial sensor channels down to the 0–3.3 V differential input range of an ADS131M04 24-bit ADC. Target: THD+N better than −100 dBc at 1 kHz, CMRR >80 dB up to 10 kHz.

**Tools Used:** KiCAD 7, Ngspice

#### System Description

Each channel uses an INA826 instrumentation amplifier (gain = 5, set by a 0.1% resistor) followed by a 2-pole differential Sallen-Key anti-aliasing filter (Butterworth, −3 dB at 20 kHz). A precision resistor divider network shifts the INA826 output to the ADC common-mode mid-supply (1.65 V). The ADS131M04 is clocked by a 4.096 MHz TCXO for low-phase-noise sampling. An LDO (LP2985, 3.3 V, 150 mA) with high-frequency bypassing powers the analogue section, separated by a ferrite bead (600 Ω @ 100 MHz, BLM18KG601) from the digital supply.

PCB is 6-layer: analogue signal / analogue ground / digital ground / digital signal / power / shield (bottom). Analogue and digital grounds are joined at a single star point under the ADC, as specified in the ADS131M04 datasheet layout recommendations. Guard rings surround all high-impedance nodes at the INA826 inputs.

#### Engineering Challenges

1. **Cross-coupling between channels at high frequency:** Early 4-layer prototype showed −62 dB channel-to-channel isolation at 10 kHz — 18 dB short of spec. Root cause traced to shared return currents on the analogue ground pour, particularly the INA826 output stage return.
2. **Sallen-Key filter gain peaking due to op-amp output impedance:** Selected OPA2134 showed 1.8 dB peaking near 40 kHz in simulation — caused by the rising open-loop output impedance interacting with the capacitive load. The simulation model matched bench behaviour, which validated the sim environment before committing to a respin.
3. **ADC input common-mode settling:** The resistor divider at the ADC differential input created an RC time constant of ~2.4 µs, causing inter-symbol interference at 512 ksps. Manifested as a −4 LSB systematic offset that varied with previous sample amplitude.

#### Solutions Implemented

1. **Ground isolation:** Moved to 6-layer stackup with dedicated analogue ground plane. Each INA826 reference pin was returned via an independent trace directly to the star-ground point rather than the pour. Channel isolation improved to −86 dB at 10 kHz.
2. **Filter op-amp substitution:** Replaced OPA2134 with OPA1612 (lower output impedance, better GBWP). Ngspice simulation with the OPA1612 macromodel showed flat response through 100 kHz. Bench FFT confirmed absence of peaking.
3. **Common-mode settling fix:** Reduced the divider resistor values from 10 kΩ to 2.2 kΩ (reducing RC to 530 ns, within the ADS131M04's acquisition window at 512 ksps). Added a 1 µF X5R bypass on the ADC VREF pin to improve reference stability.

#### Results & Performance

| Parameter | Target | Achieved |
|---|---|---|
| THD+N @ 1 kHz, −1 dBFS | <−100 dBc | −103.4 dBc |
| CMRR @ 10 kHz | >80 dB | 86 dB |
| Channel-to-channel isolation @ 10 kHz | >80 dB | 86 dB |
| Noise floor (RTI, 1 Hz–10 kHz BW) | <200 nV RMS | 148 nV RMS |
| Input offset drift (INA826 + ADC chain) | <5 µV/°C | 3.8 µV/°C |

#### GitHub-Style Summary

```
adc-frontend-4ch/
├── kicad/          # 6-layer schematic + PCB, annotated layer stack
├── sim/            # Ngspice noise, AC (Bode), filter frequency response
├── cal/            # Calibration coefficients, offset/gain trim procedure
├── docs/           # Ground architecture decision notes, CMRR test method
└── README.md
```

**Key improvements over reference design:** 6-layer isolated ground architecture vs. reference 2-layer (+24 dB CMRR), star-ground topology replacing pour return paths, filter op-amp upgrade (eliminates gain peaking at 40 kHz).

---

### Project 3 — 433 MHz ASK/OOK RF Link — Matching Network & Filter Design

**Objective:** Design and simulate the RF front-end (PA output matching network and receiver bandpass filter) for a 433.92 MHz ISM-band OOK transceiver module. Target: PA output power > +10 dBm into 50 Ω with <−40 dBc second harmonic; receiver filter insertion loss <1.5 dB within ±200 kHz passband.

**Tools Used:** Qucs-S (with SPICE backend), LibrePCB

#### System Description

The PA is built around an MMBR941M transistor biased at VCE = 3.3 V, IC = 25 mA (Class C, ~40% efficiency). The output matching network is an L-network topology (shunt capacitor → series inductor) transforming the transistor load optimum (ZL ≈ 35 + j22 Ω from load-pull approximation) to 50 Ω. Harmonic suppression is provided by a 3-pole Chebyshev low-pass filter (0.5 dB ripple, 600 MHz corner) using 0402 NP0 capacitors and a wire-wound air-core inductor to maintain Q > 40.

The receiver bandpass filter is a 3-element coupled-resonator topology, synthesised directly in Qucs-S and translated to 0402 component values. Centre frequency trimmed via a varactor (BB837) with a 0–10 V tune voltage (generated from PWM + RC filter on the host MCU) to compensate unit-to-unit component tolerance without rework.

LibrePCB was used for the compact RF PCB (55 mm × 22 mm, 2-layer). Coplanar waveguide with ground (CPWG) traces at 50 Ω (calculated: 1.6 mm trace, 0.2 mm gap on FR4 1.6 mm, Dk = 4.3). Ground stitching vias on 2 mm grid around the RF section.

#### Engineering Challenges

1. **Q degradation in the low-pass filter inductor:** Initial 0402 multilayer chip inductors had Q ≈ 18 at 433 MHz (datasheet Q measured at 25 MHz). Simulated harmonic suppression dropped from −45 dBc to −31 dBc when Q was updated from ideal to 18 in the Qucs-S model.
2. **Varactor-tuned filter pulling PA output frequency:** The varactor junction capacitance modulated the electrical length back through the board traces to the PA stage. At high tune voltages the OOK modulation showed frequency chirp of ±220 kHz, causing receiver demodulation errors.
3. **Trace impedance mismatch on LibrePCB layout:** An initial CPWG trace width calculation used a fixed Dk = 4.5 (literature value). Post-fabrication TDR measurement showed the fabricated trace impedance was 44 Ω — the board house's actual Dk was 4.1 at 433 MHz. This raised the PA output reflection loss from <0.5 dB (target) to 1.4 dB.

#### Solutions Implemented

1. **Inductor substitution:** Switched to a Coilcraft 0402CS air-core series inductor (Q ≈ 48 at 433 MHz). Qucs-S model updated with datasheet Q curve; second harmonic suppression recovered to −42 dBc.
2. **Isolation buffer stage:** Inserted an emitter-follower buffer (2N3904, biased Class A, gain ≈ 0 dB, Zout ≈ 12 Ω) between the PA output and the filter/varactor stage. The low output impedance of the buffer decoupled the varactor tuning from the PA, eliminating frequency pulling. Chirp reduced to < ±8 kHz, within OOK demodulator tolerance.
3. **Impedance correction:** Obtained board house's stack-up parameters (Dk = 4.08 at 433 MHz from their characterisation data). Recalculated CPWG: trace width revised from 1.6 mm to 1.76 mm. Corrected layout respun; TDR measured 50.2 Ω.

#### Results & Performance

| Parameter | Target | Achieved |
|---|---|---|
| PA output power into 50 Ω | >+10 dBm | +11.2 dBm |
| 2nd harmonic suppression | <−40 dBc | −42.5 dBc |
| PA efficiency (Class C) | >38% | 41% |
| RX filter insertion loss | <1.5 dB | 1.1 dB |
| RX filter 3 dB BW | 400 kHz ± 50 kHz | 390 kHz |
| Link range (−5 dBm sensitivity, open field) | >50 m | 68 m |

#### GitHub-Style Summary

```
433mhz-rf-frontend/
├── librepce/       # Schematic + 2-layer PCB (CPWG traces annotated)
├── qucs-s/         # S-parameter simulations, BPF synthesis file, LPF harmonic sim
├── docs/           # Load-pull estimation, CPWG impedance calc worksheet, TDR results
└── README.md
```

**Key improvements over generic module designs:** Varactor AFC eliminates factory alignment, air-core inductors replace multilayer chips in filter path (+23 Q), emitter-follower isolation eliminates frequency pulling artefact.

---

### Project 4 — STM32-Based Battery-Powered Sensor Node PCB

**Objective:** Design a low-power wireless sensor node around the STM32L031K6 (Cortex-M0+, 3.3 V, ultra-low-power modes) with RFM95W LoRa radio, BME280 environmental sensor, and a LiPo charge/fuel-gauge circuit. Target average supply current < 25 µA in sleep (1 measurement/minute duty cycle), PCB area < 35 cm².

**Tools Used:** KiCAD 7

#### System Description

The power architecture uses a MCP73831 LiPo charger (500 mA charge current, set by 2 kΩ PROG resistor), an LC709203F fuel-gauge IC (I²C, ±1% SOC accuracy), and a TPS62740 ultra-low-power buck converter (output: 3.3 V, Iq = 360 nA) with load-switch controlled sub-rails for the radio and sensor. A MOSFET load switch (DMG3415U, Rds(on) = 70 mΩ) gates the 3.3 V supply to the RFM95W independently of the MCU.

The STM32L031 is run from the internal 65 kHz MSI oscillator during sleep, waking via the RTC. On wake, it switches to PLL-derived 32 MHz for LoRa packet assembly, transmits, and re-enters STOP mode. The BME280 is sampled in forced mode (one-shot, 2 ms active time) to avoid continuous standby current.

PCB is 4-layer, 32 mm × 52 mm. USB Micro-B connector for charging and firmware upload (DFU mode). SWD debug header (2.54 mm, 6-pin). All bypass capacitors are 100 nF X5R 0402 placed within 0.5 mm of each supply pin per the STM32L031 datasheet layout guide. Crystal is not fitted — internal oscillator meets LoRaWAN timing requirements at this duty cycle.

#### Engineering Challenges

1. **Radio SPI bus noise coupling into ADC readings:** The RFM95W SPI clock (8 MHz, 3.3 V logic) coupled through the shared PCB power plane into the STM32L031's internal ADC reference, causing ±3 LSB noise on a 12-bit ADC channel used to read battery voltage — equivalent to ±3.6 mV error, unacceptable for SOC estimation.
2. **Sleep current higher than budgeted:** First prototypes measured 68 µA average in sleep vs. 25 µA target. The STM32 HAL library's default STOP mode left the GPIO pins for the I²C bus floating with internal pull-ups enabled (150 µA each in worst case), and the SPI CS line to the RFM95W was not driven low before sleep, leaving the radio's SPI interface partially active.
3. **LiPo charger excessive warm-up time from cold:** MCP73831 began charging immediately on USB insertion regardless of battery temperature. In environments below 5°C, charging a cold LiPo without derating violates cell safety.

#### Solutions Implemented

1. **ADC noise coupling:** The load switch was repositioned to power-gate the RFM95W before ADC sampling begins. ADC sampling is only performed in the 200 µs window while the radio sub-rail is off. This eliminated the coupling entirely — ADC noise floor returned to ±0.5 LSB (thermal). Additionally, a 10 µF + 100 nF bulk/bypass pair was added directly at VDDA.
2. **Sleep current fix:** Rewrote the STM32 low-power entry routine to (a) configure all unused GPIO pins as analogue-mode (floating, no pull, no output driver) before STOP entry, (b) de-assert radio CS and force radio to SLEEP mode via SPI command before entering MCU STOP. Post-fix measured sleep current: 18.2 µA average (including 360 nA TPS62740 Iq, 5.5 µA STM32 STOP, 4 µA fuel-gauge, 8 µA RFM95W sleep mode).
3. **Cold-charge protection:** Added an NTC thermistor (10 kΩ B3950) in a resistor divider connected to the MCP73831 THERM pin. Values chosen to inhibit charge below 5°C and above 45°C per MCP73831 application note thresholds.

#### Results & Performance

| Parameter | Target | Achieved |
|---|---|---|
| Average sleep current (1 min duty cycle) | <25 µA | 18.2 µA |
| Battery life (1100 mAh LiPo) | >800 hours | ~1,010 hours estimated |
| ADC noise on VBAT reading | <2 LSB (12-bit) | 0.6 LSB |
| PCB area | <35 cm² | 16.6 cm² |
| LoRa TX current (peak, 20 dBm) | — | 118 mA (within cell spec) |
| Over-temperature charge cutoff | 40–45°C | Inhibits at 44°C |

#### GitHub-Style Summary

```
stm32-lora-sensor-node/
├── kicad/          # Schematic + 4-layer PCB, fab outputs, BOM
├── firmware/       # STM32CubeIDE project, low-power HAL layer, LoRaWAN stack integration
├── docs/           # Power budget worksheet, current measurement log, NTC curve calc
└── README.md
```

**Key improvements over off-the-shelf modules:** 38% lower sleep current vs. similar open-source nodes, power-gated radio eliminates ADC coupling, NTC-based charge derating for safe outdoor deployment.

---

### Project 5 — 2nd-Order Active Bandpass Filter — Monte Carlo Tolerance Analysis

**Objective:** Design and simulate a 2nd-order multiple-feedback (MFB) bandpass filter centred at 1 kHz (±5 Hz), Q = 10, passband gain = 0 dB. Quantify the effect of component tolerances on centre frequency and Q using Monte Carlo simulation, and select component tolerance grades to meet ±50 Hz fc drift across production units.

**Tools Used:** Ngspice, KiCAD (prototype validation board)

#### System Description

The MFB topology was chosen over a state-variable filter for its component count efficiency (5 passives, 1 op-amp) at Q = 10. Component values were derived from the MFB design equations: R1 = 31.83 kΩ, R2 = 3.183 kΩ, C1 = C2 = 10 nF, R3 = 15.92 kΩ. The op-amp is an OPA2134 (GBWP = 8 MHz, sufficient for 1 kHz at Q = 10 where open-loop gain requirement at fc is ~200×). The MFB topology inverts the signal — a second stage was included as a unity-gain inverting buffer to restore polarity for the application.

Ngspice was used for three distinct simulation phases: nominal AC analysis, sensitivity analysis (parameter stepping ±5% on each component individually), and a 1000-run Monte Carlo sweep with Gaussian random variation applied to each component (σ = tolerance/3, modelling a 3σ process).

#### Engineering Challenges

1. **Q sensitivity to resistor tolerance:** Analytical sensitivity analysis showed that Q has a particularly high sensitivity to R3 (∂Q/∂R3 = 1.8 at nominal). Using 5% resistors on R3 caused the Monte Carlo-simulated Q distribution to span 7.2–13.6 (±36% of nominal Q = 10) — far beyond the ±10% application requirement.
2. **Centre frequency drift with temperature:** First prototype validation PCB measured fc drifting +18 Hz between 20°C and 70°C. The 10 nF capacitors were X7R material; X7R has ±15% capacitance variation over temperature. At 70°C, C had dropped ~4% from nominal, shifting fc upward.
3. **Op-amp gain-bandwidth limitation:** At Q = 10, the MFB filter requires significant op-amp gain inside the loop at fc. Simulating with a realistic OPA2134 model versus an ideal voltage source revealed a +0.3 dB passband gain error and a +4 Hz shift in fc — acceptable, but the interaction needed to be documented to avoid surprises during component substitution.

#### Solutions Implemented

1. **Tolerance grade optimisation from Monte Carlo:** Monte Carlo results guided specific component grade selection rather than blanket over-specification. R3 was changed to 0.1% (Vishay TNPW0402), R1/R2 to 1% (standard thin-film). C1/C2 remained 5% (NP0 material, see below). This reduced simulated Q span to 9.4–10.7 — within the ±10% requirement — while avoiding the cost of specifying 0.1% across all five passives. Monte Carlo fc spread: ±24 Hz (3σ), within the ±50 Hz requirement.
2. **Capacitor dielectric change:** Replacing X7R with NP0 (C0G) 10 nF 0402 capacitors reduced temperature coefficient from ±15%/−55°C+125°C to ±30 ppm/°C. Bench-measured fc drift 20°C to 70°C: +2.1 Hz — a 9× improvement.
3. **GBWP sensitivity documented:** A parameterised Ngspice sweep confirmed that any substitute op-amp with GBWP > 3 MHz introduces <1 Hz fc shift. This criterion was added to the BOM as a minimum GBWP constraint, protecting against future sourcing substitutions.

#### Results & Performance

| Parameter | Requirement | Simulated (Monte Carlo 3σ) | Measured (5-unit sample) |
|---|---|---|---|
| Centre frequency accuracy | 1000 ± 50 Hz | 1000 ± 24 Hz | 1000 ± 19 Hz |
| Q range (production spread) | 10 ± 10% | 9.4–10.7 | 9.7–10.4 |
| fc temperature drift (20–70°C) | <10 Hz | N/A | +2.1 Hz |
| Passband gain | 0 dB ± 0.5 dB | −0.3 dB nominal | −0.28 dB measured |

#### GitHub-Style Summary

```
mkb-bpf-1khz-montecarlo/
├── sim/            # Ngspice netlists: nominal AC, sensitivity sweep, 1000-run Monte Carlo
├── kicad/          # 2-layer validation PCB, 4-pin SMA-breakout format
├── analysis/       # Python scripts to parse Ngspice Monte Carlo output → histogram plots
├── docs/           # Component selection rationale, GBWP constraint derivation
└── README.md
```

**Key improvements:** Simulation-guided tolerance selection (targeted 0.1% only where sensitivity demands it) rather than blanket over-spec; C0G substitution eliminates temperature-driven fc drift; Monte Carlo methodology reproducible for any MFB design.

---

## Ongoing Project — AI-Assisted PCB Routing Optimisation for Mixed-Signal Boards

**Status: Active Development — Phase 2 of 3**

### Background & Motivation

Current commercial autorouters perform topologically correct routing but are unaware of signal integrity constraints — return-path continuity, high-frequency decoupling placement priority, or differential pair timing. The goal of this project is to develop an open-source, AI-augmented routing assistant that operates as a KiCAD scripting plugin and provides constraint-aware routing suggestions ranked by signal integrity impact.

### What Has Been Built So Far

**Phase 1 (Complete):**
- A Python-based KiCAD scripting plugin (using the `pcbnew` API) that analyses an existing PCB layout and generates a signal-integrity audit report: identifies split-plane crossings, missing high-frequency decoupling (capacitors not within 0.5 mm of power pins), unstitched ground regions, and differential pair length mismatches.
- A labelled dataset of 42 open-source KiCAD PCBs (from KiCad EDA GitHub repositories and OSHPark community files), manually annotated for "good" vs. "problematic" routing decisions against a defined rubric (6 signal-integrity criteria).
- Baseline rule-based audit validated against 8 known-good production PCBs: 94% recall on critical violations, 76% precision (false positives mainly from intentional RF ground gaps misidentified as splits).

**Phase 2 (In Progress):**
- Fine-tuning a small Graph Neural Network (GNN) model (PyTorch Geometric) to classify routing regions in the KiCAD PCB netlist graph as compliant or non-compliant per signal integrity rules. Early training (30 epochs, 38-PCB train split) achieves 81% validation accuracy on the held-out 4-PCB test set.
- Integrating the GNN inference output back into the KiCAD plugin as a visual heatmap overlay (implemented as a KiCAD `PCB_LAYER` render layer), highlighting high-risk regions before final routing is committed.
- Current bottleneck: the dataset is too small for robust generalisation. Exploring procedural PCB generation (generating synthetic PCBs with known violations in `pcbnew` scripting) to augment training data.

### Technical Direction

The final system is designed to be interactive, not prescriptive: the engineer remains in control, and the tool provides ranked explanations ("This via crosses the ADC ground split — return current will detour 14 mm, estimated noise increase: ~8 mV at 10 MHz"). The explanatory layer is built using a template-based natural language generation module that maps GNN feature activations to human-readable rationale.

### Next Steps

1. Expand dataset to 150+ PCBs using procedural generation of parametric violation classes
2. Evaluate GNN against a transformer-based alternative (PCB topology embedded as adjacency matrix input)
3. Integrate routing suggestion mode: from a detected violation, propose 1–3 corrective layout changes (via stitching, copper pour extension, component repositioning) as interactive DRC-style markers within KiCAD
4. Benchmark against KiCAD's native DRC and a commercial SI rule-check tool (Altium's PDN Analyser) on the same test PCB set
5. Publish dataset and model weights under permissive open-source licence; submit plugin to KiCAD PCM (Plugin and Content Manager)

### GitHub-Style Summary

```
kicad-si-advisor/
├── plugin/         # KiCAD pcbnew Python plugin (audit + heatmap overlay)
├── model/          # PyTorch Geometric GNN, training scripts, checkpoint
├── dataset/        # PCB annotation tool, labelled JSON dataset (38 PCBs), schema
├── synth/          # Procedural PCB violation generator (pcbnew scripting)
├── docs/           # Architecture overview, annotation rubric, benchmark plan
└── README.md
```

**Why this matters:** Existing open-source routing tools are geometrically aware but signal-integrity blind. This project aims to embed engineering domain knowledge into the layout tool workflow — reducing the number of PCB respins caused by SI issues discovered only at the bench.

---

## Engineering Philosophy

> Simulation is not a replacement for measurement — it is a tool for narrowing the hypothesis space before you solder anything. Every decision in a design should trace back to either a simulation result, a datasheet constraint, or a measured outcome. "It should work" is not an engineering argument.

---

*Portfolio last updated: 2025. All projects represent original design and simulation work. Schematics, simulation netlists, and fabrication outputs available on request or via linked repositories.*
