# BioNode Scope and Requirements (V1 vs V2)

**Project:** Wearable BioNode  
**Updated:** 2026-12-13

---

## 1. Overview

Wearable BioNode is a compact (`30 × 30 mm`, dual-PCB) heterogeneous-core biosignal smartwatch built around an application processor running Linux with a touchscreen GUI alongside an always-on real-time microcontroller core for continuous physiological sensing and low-power display control. It combines multi-modal biosignal acquisition (ECG/EMG, PPG/SpO₂/HR, EDA, skin/body temperature, and IMU motion-artifact cancellation) with a tiered emergency beacon (GNSS self-location with BLE phone relay, terrestrial LoRa, and S-band satellite fallback).

### Guiding principle

- **V1:** Functional AP-class dev and bring-up build that proves the heterogeneous architecture end to end (not sealed, not consumer-polished).

- **V2:** Consumer-ready sealed wearable with wireless charging, refined mechanical form, and a custom Linux image.

### How to read this document

This document intentionally separates **stable requirements** from **changeable implementation choices**:

- **Sections 2–3 and 5–8** define the *product boundary, prioritized requirements, exit criteria, risks, and open decisions*. These should remain stable unless project scope itself changes.

- **Section 4** captures the *current V1 design/implementation baseline* (specific ICs and architectural choices) that satisfies Section 3. Parts can be swapped there (and in the authoritative [HLD](hardware/Wearable%20BioNode.drawio) and `docs/hardware/` design docs) without constituting a scope change.

- Within V1 requirements, priorities follow MoSCoW: **Must** (required for V1 Done), **Should** (expected in V1 unless blocked by a documented tradeoff), and **Could** (V1 nice-to-have; explicitly non-blocking for V1 Done).

---

## 2. Scope Boundary (V1 vs V2)

### 2.1 V1 in-scope summary (requirements level)

- **Compute & OS:** Single heterogeneous SoC with an AP Linux domain (minimally modified vendor BSP) and an always-on RTOS sensing/control domain; discrete self-routed DRAM and non-volatile storage.

- **Display:** Wearable AMOLED touchscreen (~1.78"–1.8") with **tiered display ownership**: rich Linux GUI when awake and an always-on/low-power UI driven by the RT domain with the AP domain and external DRAM powered down.

- **Biosignal sensing:** Continuous always-on PPG/SpO₂/HR, bipolar EDA, body temperature, and IMU motion tracking; on-demand 24-bit ECG and EMG with IMU-driven motion-artifact cancellation; general ESD protection on electrode inputs.

- **Connectivity & emergency beacon:** BLE phone-tethered link for smartphone/cellular relay; GNSS L1 self-location; dual-band LoRa / S-band satellite fallback; time-multiplexed radio coexistence. Wi-Fi hardware is present opportunistically, not gated for V1.

- **Power:** Single-cell LiPo battery with integrated BMS, charger, fuel gauge, cascaded software/hardware UVLO, multi-rail PMIC sequencing, clean low-noise analog rail, and A1 PMIC `VSYS` discharge mitigation.

- **Interface & mechanical:** Unsealed dev/bring-up dual-PCB stack (`30 × 30 mm` target) with a direct USB-C port for charging, flashing, data, and serial console.

### 2.2 V2 deferred summary

- Sealed, waterproof consumer enclosure and refined mechanical industrial design (no user-facing USB-C port).

- Cordless drop-on wireless charging plus wireless data sync/OTA over BLE and Wi-Fi (with hidden internal wired recovery).

- Full production Wi-Fi stack and integration.

- Custom Yocto Linux image tailored to BioNode and on-device ML inference.

- Staged defibrillation protection on electrode inputs, finalized skin-contact electrode materials, and optical bonding/cover glass touch tuning.

- Migration to `PCA9460BAUKZ` (A2 silicon) to remove the ER1 `VSYS` bleed workaround once stock is available.

### 2.3 Explicitly out of scope (for now)

- **Cellular / LTE modem:** Excluded from both V1 and V2 currently due to PCB/RF complexity, antenna volume, and power budget. LTE-dependent features are accessed through the user's phone over BLE; LTE is reconsidered only for V2+.

- **Custom SiP or commercial SoM:** A custom SiP is infeasible at personal-project scale and commercial SoMs exceed the `30 × 30 mm` envelope; discrete self-routed SoC and LPDDR4X are used instead.

- **Magnetic pogo-pin dock:** Excluded from V1 because a pogo-to-USB dock adds mechanical complexity and cost (V1 uses direct USB-C; V2 targets wireless charging with internal recovery points).

- **Waterproofing / IP sealing in V1:** Explicitly excluded from the V1 dev/bring-up build.

- **Formal medical regulatory certification (IEC 60601 / FDA):** Medical standards (`IEC 60601-2-27`, `ISO 80601-2-61`, `ISO 80601-2-56`, `IEC 80601-2-49`) serve as engineering references only, not a formal certification deliverable.

---

## 3. V1 Requirements

### 3.1 Functional requirements

| ID | Priority | Subsystem | Requirement |
| :--- | :---: | :--- | :--- |
| **FR-01** | **Must** | Compute / OS | Run a heterogeneous dual-domain system: an AP domain running Linux for rich UI/applications and an always-on RT domain running an RTOS for sensing and power-state control. |
| **FR-02** | **Must** | Display | Drive a wearable AMOLED touchscreen GUI from the Linux AP domain when active. |
| **FR-03** | **Must** | Display | Support tiered display ownership: drive a low-power / always-on UI from the RT domain using internal SRAM framebuffer memory while the AP domain and external DRAM are powered down. |
| **FR-04** | **Must** | Sensing | Continuously acquire heart rate & blood oxygen (PPG/SpO₂), electrodermal activity (EDA), body temperature, and motion (IMU) from the always-on RT domain. |
| **FR-05** | **Must** | Sensing | Support on-demand 24-bit ECG and EMG capture (sharing skin electrodes between EMG and EDA via analog multiplexing) with IMU-driven motion-artifact cancellation on sensitive channels. |
| **FR-06** | **Must** | Sensing | Provide general ESD protection on skin-contact electrode inputs suitable for safe bring-up handling (defibrillation clamping deferred to V2). |
| **FR-07** | **Must** | Radios / Beacon | Implement an emergency beacon workflow pairing anomaly detection and GNSS L1 self-location with tiered alerting: BLE phone relay first, with LoRa / S-band satellite fallback when out of phone/cellular reach. |
| **FR-08** | **Must** | Radios | Provide BLE connectivity to a paired smartphone for phone-tethered internet/cellular features and data transfer. |
| **FR-09** | **Must** | Radios | Time-multiplex BLE, GNSS, and LoRa/S-band radios for RF coexistence without degrading biosignal sensing accuracy. |
| **FR-10** | **Must** | Power | Provide 1S LiPo charging, cell protection, fuel gauging, and cascaded UVLO: a software UVLO threshold first shuts down most subsystems into a low-power state (keeping minimal functions such as low-battery indication available), followed by a final hardware UVLO cutoff once the battery is completely depleted. |
| **FR-11** | **Must** | Interface | Provide a direct USB-C connection for charging, host data transfer, serial debug console, and firmware/OS flashing. |
| **FR-12** | **Must** | DSP / Firmware | Execute real-time biosignal filtering and motion-artifact cancellation on the RT core (starting with CMSIS-DSP). |
| **FR-13** | **Should** | Radios | Populate and verify both sub-GHz terrestrial LoRa and S-band satellite RF paths on the LoRa transceiver (subject to V1 RF staging decision `OD-07`). |
| **FR-14** | **Could** | Radios | Opportunistically test full 2.4 GHz Wi-Fi capabilities on the combo radio hardware to evaluate transitioning to fully wireless operation (wireless sync and OTA updates without a wired port in V2); explicitly not a V1 completion gate. |
| **FR-15** | **Could** | DSP / Firmware | Evaluate offloading real-time biosignal DSP pipelines to the dedicated Tensilica DSP core as a secondary step in V1. |

### 3.2 Non-functional requirements and constraints

| ID | Priority | Category | Requirement / Constraint |
| :--- | :---: | :--- | :--- |
| **NFR-01** | **Must** | Form Factor | Fit electronics onto a two-board mezzanine stack targeting `30 × 30 mm` (Compute PCB 8-layer HDI, Sensor PCB 6-layer) using discrete self-routed SoC and DRAM. |
| **NFR-02** | **Must** | Display Envelope | Display module footprint `< 40 × 40 mm` (~1.78"–1.8" wearable AMOLED) with integrated display driver and capacitive touch. |
| **NFR-03** | **Should** | Battery Life | Target ~18–24 h mixed active use (with screen timeout and tiered always-on display) and ~2.5–3 day base-system floor (radios off) on a 1S LiPo (~500–800 mAh). |
| **NFR-04** | **Must** | Analog Integrity | Supply sensitive analog front ends from a dedicated ultra-low-noise regulated rail (avoiding ferrite-bead PDN filters) and partition boards to prevent RF desense and RF rectification DC offsets. |
| **NFR-05** | **Must** | Power Recovery | Recover deterministically from dead-battery/UVLO power cycles, including mitigating `PCA9460BUKZ` A1 errata (`VSYS < 200 mV` prior to USB re-application) with minimal standby leakage and zero pull-up back-feeding. |
| **NFR-06** | **Must** | Cost & Sourcing | Use components sourceable at low MOQ (LCSC / JLC global sourcing / low-MOQ distributors); target `< 70 CAD` for the display module. |
| **NFR-07** | **Must** | Mechanical | Unsealed dev/bring-up hardware; waterproofing, optical bonding, and consumer industrial design are not required in V1. |
| **NFR-08** | **Should** | Headroom | Size compute, RAM, and storage with sufficient headroom so V2 custom Yocto Linux and on-device ML remain viable without re-architecting the Compute PCB. |
| **NFR-09** | **Should** | Reference Standards | Use `IEC 60601-2-27` (ECG), `ISO 80601-2-61` (SpO₂), `ISO 80601-2-56` (temp), and `IEC 80601-2-49` as engineering design targets (non-certified). |

### 3.3 V1 nice-to-have (explicitly not required for V1 Done)

The following items are tracked for V1 exploration only and **do not gate V1 completion**:

- Testing full 2.4 GHz Wi-Fi capabilities on the combo IC to evaluate transitioning to fully wireless operation in V2 (`FR-14`).

- Offloading DSP workloads to the dedicated Tensilica DSP core (`FR-15`).

- Dual-band sub-GHz terrestrial LoRa if V1 stages S-band satellite first (`FR-13` / `OD-07`).

- Consumer-polished smartwatch UI styling beyond a functional Linux touchscreen demonstration.

---

## 4. V1 Design / Implementation (Current Baseline)

> **Note:** This section records the *current* part selections and architecture satisfying Section 3. It is changeable as engineering progresses. Authoritative schematic-level/block details live in [Wearable BioNode.drawio](hardware/Wearable%20BioNode.drawio) and the subsystem docs under `docs/hardware/`.

- **Compute & architecture:** Single NXP i.MX 8ULP SoC (`MIMX8UD5DVK08SC`) with dual Cortex-A35 (800 MHz) AP domain, Cortex-M33F (216 MHz) RT domain with 768 KB Shared SRAM (SSRAM), and LPAV/Flex domain. Two-board mezzanine stack: Compute PCB (`30 × 30 mm`, 8-layer HDI) + Sensor PCB (`30 × 30 mm`, 6-layer).

- **Memory & storage:**
  - External RAM: Samsung `K4U6E3S4AA-MGCL` (2 GB LPDDR4X, 4266 MT/s, FBGA-200).
  - RT-domain flash: Infineon `S25FS512SDSBHB213` (512 Mbit / 64 MB QSPI NOR Flash on FlexSPI, XIP-capable).
  - AP managed storage: eMMC 5.1 (tracked in HLD and power docs; currently FORESEE `FEMDNN064G-C9A61`, 64 GB FBGA-153, pending final BSP storage budget in `OD-05`).

- **Sensing:**
  - ECG/EMG: TI `ADS1292` (24-bit AFE, on-demand ECG).
  - PPG/SpO₂/HR: ADI `MAX86141` with `SFH 7015` (Red/IR LED), `CT DBLP31.12` (Green LED), and `SFH 2704A` (photodiode).
  - EDA/GSR: ADI `AD5940BCBZ-RL7` (bipolar), sharing electrodes with EMG via TI `MUX509`.
  - Body temperature: TI `TMP117`.
  - Motion/IMU: ST `LSM6DSV16X` (with QVAR) for motion tracking and artifact cancellation.

- **Radios & RF:**
  - BLE / Wi-Fi 6 combo: NXP `IW610BUK/A1ZDIZ` on `USB1` (2.4 GHz shared front end with SAW filter).
  - GNSS L1: u-blox `MAX-M10S-00B-01` with external SAW filter, LNA, and passive 1575.42 MHz antenna (likely FPC).
  - Dual-band LoRa / S-band satellite: Semtech `LR1121` with 32 MHz TCXO, per-band SAW filtering, and LC matching.

- **Display:**
  - Preliminary module: DisplayModule `DMGXO0178X3CA` (1.78" `368 × 448` AMOLED, `ICNA3311`/`CO5300` 1-lane MIPI-DSI, `CHSC5816` I2C on-cell touch); see [display.md](hardware/display.md) and `OD-01`.
  - Always-on framebuffer: Single 24-bit RGB888 buffer (`494.6 KB`) fits in RTD Shared SRAM (`768 KB`, leaving `273.4 KB` headroom) via `NIC_LPAV -> Shared SRAM (S6)`; see [imx8ulp-memory-architecture.md](hardware/imx8ulp-memory-architecture.md).

- **Power:**
  - Main PMIC: NXP `PCA9460BUKZ` (A1 silicon) with stock OTP power-on sequencing. Separate 1.0 V bucks for RTD (`VDD1V0_M33` / `PCA_BUCK_2`) and APD (`VDD1V0_A35` / `PCA_BUCK_3`).
  - Tiered display rail deviation: `VDD_DIG2` (LPAV) and shorted `VDD_DSI11` re-homed to `VDD1V0_M33` so M33 can power only `PS11` (MIPI-DSI) + `PS13` (Display NIC/SRAM/DC Nano/GPU2D) while APD stays off (see [tiered-display-power.md](hardware/tiered-display-power.md) and [power-managment.md](hardware/power-managment.md)).
  - ER1 mitigation: Active `VSYS` discharge/bleed circuit to pull `VSYS < 200 mV` before USB re-application.
  - BMS / Charger / Fuel gauge: ADI `MAX17335X22+T` with planned software/hardware cascaded UVLO.
  - Boost & analog rail: 5.2 V boost converter (feeds PMIC `LDO2`/`LDO3` and TI `TPS7A2050PDQNR` 5 V 300 mA ultra-low-noise analog LDO; boost IC reconciliation `TPS61020DRC` vs `TPS610333DRLR` tracked in `OD-04`).
  - Battery: 1S LiPo, 500–800 mAh target (2-pin JST).

- **Interface:** Direct USB-C connector on `USB0` for charging, data, flashing, and serial console.

- **OS & software:** NXP vendor Linux BSP (minimal modification) on Cortex-A35; Zephyr RTOS with CMSIS-DSP on Cortex-M33F.

---

## 5. V1 Definition of Done (Exit Criteria)

V1 is considered **complete** when all of the following are demonstrated on assembled BioNode hardware (unsealed dev build):

- [ ] **DoD-01 (Power & Recovery):** Board powers up reliably from battery and USB-C; `MAX17335` charging, protection, fuel-gauge telemetry, and cascaded UVLO operate as designed; `VSYS` bleed circuit recovers cleanly from immediate USB re-plug after UVLO (`ES_PCA9460` ER1).

- [ ] **DoD-02 (AP Linux Bring-up):** Cortex-A35 boots the NXP Linux BSP from non-volatile storage with LPDDR4X stable and renders a responsive touchscreen GUI on the AMOLED panel.

- [ ] **DoD-03 (Tiered Display Ownership):** Cortex-M33 (Zephyr) independently drives a low-power/always-on UI over 1-lane MIPI-DSI from internal Shared SRAM with Cortex-A35 (APD) and LPDDR4X powered down, and cleanly hands display ownership between RT and AP power states.

- [ ] **DoD-04 (Continuous & On-Demand Sensing):** All biosignal channels (PPG/SpO₂/HR, bipolar EDA, body temperature, IMU, and on-demand ECG/EMG including `MUX509` switching) acquire verified waveforms on the Sensor PCB.

- [ ] **DoD-05 (Real-Time DSP):** CMSIS-DSP running on Cortex-M33F demonstrates real-time filtering and IMU-driven motion-artifact cancellation on sensitive biosignal channels.

- [ ] **DoD-06 (BLE Phone Relay):** BLE connects to a paired smartphone and reliably transfers telemetry and emergency alert payloads.

- [ ] **DoD-07 (GNSS & Emergency Beacon):** GNSS acquires a valid position fix and the end-to-end emergency beacon flow is demonstrated (anomaly trigger → GNSS fix → BLE phone relay, plus LoRa/S-band fallback packet transmission on the populated V1 RF path(s)).

- [ ] **DoD-08 (RF / Analog Coexistence):** Time-multiplexed radio activity does not cause unrecoverable RF desense or corrupt analog biosignal baselines (no prohibitive RF rectification DC offset).

- [ ] **DoD-09 (Wired Dev Interface):** Direct USB-C supports simultaneous/repeatable charging, host data transfer, serial console, and firmware/OS flashing.

- [ ] **DoD-10 (Power Baseline Measured):** Active, tiered always-on display, and low-power sensing currents are measured and documented against the V1 battery-life targets (`NFR-03`) to inform V2 sizing.

---

## 6. V2 Scope (Deferred)

Items deliberately deferred to V2 to keep V1 bring-up tractable:

- **Mechanical & enclosure:** Sealed, waterproof consumer wearable housing, industrial design, cover glass, optical bonding, enclosure-integrated touch tuning, and finalized consumer skin-contact electrode materials/mechanics.

- **Charging & updates:** Remove user-facing USB-C port in favor of drop-on wireless charging plus wireless data sync and OTA updates over BLE/Wi-Fi; retain a hidden internal wired recovery path (SWD/test points or service connector) for un-bricking.

- **Connectivity:** Full production Wi-Fi stack and integration (sync, OTA, direct network access) on the 2.4 GHz front end.

- **Sensing safety:** Staged defibrillation protection on electrode inputs (coarse clamp, leakage-limiting series resistance, fine bidirectional TVS clamp) alongside ESD protection.

- **Power silicon:** Migrate PMIC to `PCA9460BAUKZ` (A2 silicon) once globally stockable, retiring the ER1 `VSYS` active discharge workaround.

- **OS, ML & sizing:** Custom purpose-built Yocto Linux image, on-device ML inference for biosignal analysis/anomaly detection, and RAM/storage capacity tuning grounded in V1 utilization measurements.

---

## 7. Risks and Mitigations

| ID | Risk | Likelihood | Impact | Mitigation | Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **R-01** | **`PCA9460BUKZ` A1 errata (`ES_PCA9460` ER1):** If USB power is reapplied after UVLO before `VSYS < 200 mV`, internal `VINT` LDO fails to initialize and stalls boot; A2 silicon is out of stock globally. | High | High | Design and simulate a low-leakage active `VSYS` discharge/bleed circuit; audit all rails/pull-ups for back-feeding into `VSYS`; migrate to A2 silicon in V2. | Open |
| **R-02** | **Tiered M33-driven MIPI-DSI & power-rail deviation unproven:** Moving `VDD_DIG2`/`VDD_DSI11` to `VDD1V0_M33` conflicts with Sec 4.3.1 rule requiring `VDD_DIG2` and `VDD_DDR_PLL` to be powered/tracked together; TRDC/XRDC SSRAM access and `PCA_BUCK_2` load/noise are unverified. | Medium | High | Reconcile `VDD_DDR_PLL` and `VDDQX_AO`/`VDDQX` sequencing/DVFS rules on paper first; validate M33-only MIPI-DSI from SSRAM with APD/DDR off on an **i.MX 8ULP EVK** before PCB layout. | Open |
| **R-03** | **Display Linux DRM / touch driver gap:** Preliminary `DMGXO0178X3CA` (`ICNA3311`/`CHSC5816`) has Zephyr support but no official NXP Linux DRM or touch driver for i.MX 8ULP. | High | Medium | Search for an ~1.8" AMOLED module with official NXP i.MX 8ULP Linux DRM/touch support; if none fits, time-box and validate custom Linux driver bring-up on EVK early. | Open |
| **R-04** | **RF desense & RF rectification into analog AFEs:** Co-located BLE, GNSS, and LoRa/S-band on a `30 × 30 mm` stack can couple into microvolt ECG/EMG/EDA front ends (creating DC offsets) or desense GNSS/LoRa receivers. | Medium | High | Careful Compute vs. Sensor PCB domain partitioning, solid return planes, dedicated ultra-low-noise LDO (`TPS7A2050`), time-multiplexed radio scheduling, and input RF filtering on AFE channels. | Open |
| **R-05** | **Component sourcing & cost volatility:** Low-stock/expensive discrete parts (`MIMX8UD5DVK08SC`, `K4U6E3S4AA-MGCL`, `PCA9460`, unprotected 500–800 mAh LiPo) risk BOM churn or build delays. | Medium | Medium | Verify LCSC/JLC global stock early, pre-order long-lead silicon before freezing layout footprints, and keep alternate footprints/parts documented where feasible. | Mitigating |
| **R-06** | **Discrete LPDDR4X & 8-layer HDI layout complexity:** Self-routing 4266 MT/s LPDDR4X and BGA fanout inside `30 × 30 mm` without a SoM has tight SI, impedance, and fab tolerances. | Medium | High | Follow NXP i.MX 8ULP Hardware Developer's Guide (`IMX8ULPHDG`), EVK schematics, and open-source `Pi.MX8` reference layout; verify fab HDI capabilities early. | Open |
| **R-07** | **Embedded Linux & heterogeneous software ramp:** Bootloader, kernel, devicetree, DRM, Zephyr, and AMP power handoff represent a steep ramp without prior software background. | High | High | Use stock NXP vendor Linux BSP with minimal edits in V1; keep DSP on CMSIS-DSP initially; build foundational embedded Linux skills and test on an EVK prior to custom board bring-up. | Mitigating |
| **R-08** | **V1 over-scoping / scope creep:** Pulling V2 features (wireless charging, Yocto, ML, defib) or non-gating `Could` items (Wi-Fi, Tensilica DSP) into the V1 critical path delays working hardware. | Medium | High | Enforce this V1/V2 scope boundary and DoD strictly; treat `Could` items as post-DoD stretch work only. | Mitigating |
| **R-09** | **Compact wearable antenna efficiency & `IW610` bring-up:** Chip antennas on a tiny ground plane are tuning-sensitive; `IW610` combo RF front end is still preliminary. | Medium | Medium | Evaluate FPC antennas alongside chip antennas, leave pi-matching networks on every RF feed, and keep Wi-Fi non-gating for V1. | Open |

---

## 8. Open Decisions

| ID | Decision | Options | Blocks | Priority | Target |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **OD-01** | **Display module & Linux driver path** | (A) Find ~1.8" AMOLED with official NXP i.MX 8ULP Linux DRM + touch drivers; (B) Lock `DMGXO0178X3CA` (`ICNA3311`/`CHSC5816`) and write custom Linux drivers. | Compute schematic, connector footprint, Linux UI bring-up | **P0** | Before Compute schematic start |
| **OD-02** | **Tiered display power & SSRAM validation** | Reconcile `VDD_DDR_PLL` & `VDDQX_AO`/`VDDQX` sequencing with `VDD_DIG2` on `VDD1V0_M33`; verify TRDC/XRDC SSRAM access, RTD panel control, and `PCA_BUCK_2` load/noise on an i.MX 8ULP EVK. | Power tree lock, Compute schematic & PCB layout | **P0** | Before PCB layout freeze |
| **OD-03** | **Two-board circuit-domain partitioning** | Define exact placement of RF, digital, power, and analog blocks across Compute vs. Sensor PCBs and mezzanine pinout to prevent desense and RF rectification. | HLD finalization, both schematics, mezzanine connector selection | **P0** | Before schematic capture |
| **OD-04** | **Power tree finalization** | Complete IC load-current tally on `PCA9460BUKZ`, reconcile 5.2 V boost IC (`TPS61020DRC` vs `TPS610333DRLR`), finalize battery capacity, design ER1 `VSYS` bleed circuit, and specify `MAX17335` cascaded UVLO. | Power schematic, BOM lock | **P0** | Before schematic capture |
| **OD-05** | **V1 Linux BSP & AP storage/RAM budget** | Select exact NXP vendor BSP image and GUI stack; quantify RAM and eMMC storage requirements (confirming AP storage part/capacity). | Software bring-up plan, AP storage lock | **P1** | Before EVK bring-up |
| **OD-06** | **V1 ESD-only electrode protection** | Design simplified ESD-only protection network on Sensor PCB electrode inputs (replacing 3-stage GDT/R/TVS defib stage) and update HLD (plus pogo-to-USB-C update). | Sensor PCB schematic, HLD completion | **P1** | Before Sensor schematic capture |
| **OD-07** | **Dual-band LoRa RF staging & antennas** | (A) Populate both sub-GHz terrestrial LoRa and S-band satellite RF paths on `LR1121` in V1; (B) Stage S-band first and defer sub-GHz. Finalize FPC vs. chip antennas across RF bands. | RF schematic, board area budget, HLD completion | **P1** | After processor subsystem lock |

---

## 9. References

- **High-Level Diagram (HLD):** [Wearable BioNode.drawio](hardware/Wearable%20BioNode.drawio)

- **Power Architecture:** [power-managment.md](hardware/power-managment.md)

- **Tiered Display Power:** [tiered-display-power.md](hardware/tiered-display-power.md)

- **Display Specification:** [display.md](hardware/display.md)

- **SoC Memory Architecture:** [imx8ulp-memory-architecture.md](hardware/imx8ulp-memory-architecture.md)

- **Engineering Log:** [project-log.md](project-log.md)

- **Component Datasheets & NXP Reference Docs:** `docs/hardware/external/docs-critical/`
