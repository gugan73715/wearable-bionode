# BioNode V1 Scope and Requirements

| Field | Value |
|---|---|
| Document | BioNode V1 Scope |
| Version | v1.1 |
| Applies to | V1, board Rev A and later |
| Status | Released |
| Date | 2026-12-17 |
| Author | Gugan |

---

## 1. Overview

Wearable BioNode is a compact (`30 × 30 mm`, dual-PCB) biosignal smartwatch built on a single heterogeneous processor combining a dual-core Cortex-A35 Application Domain (running Linux with a touchscreen GUI) and a single-core Cortex-M33 Real-Time Domain (always-on physiological sensing and low-power display control). It pairs multi-modal biosignal acquisition (ECG/EMG, PPG/SpO₂/HR, EDA, skin/body temperature, and IMU motion-artifact cancellation) with a tiered emergency beacon (GNSS self-location with BLE phone relay, terrestrial LoRa, and S-band satellite fallback).

### Guiding principle

- V1 is a functional AP-class dev and bring-up build that proves the heterogeneous architecture end to end (not sealed, not consumer-polished).

- V2 is a consumer-ready sealed wearable with wireless charging, refined mechanical form, and a custom Linux image.

### How to read this document

This document intentionally separates **stable requirements** from **changeable implementation choices**:

- Sections 2 to 3 and 5 to 8 define the product boundary, prioritized requirements, exit criteria, risks, and open decisions. These should stay stable unless project scope itself changes.

- Section 4 captures the current V1 design/implementation baseline (specific ICs and architectural choices) that satisfies Section 3. Parts can be swapped there (and in the authoritative [HLD](hardware/Wearable%20BioNode.drawio) and `docs/hardware/` design docs) without changing scope.

- Within V1 requirements, priorities are **Must** (required for V1 Done), **Should** (expected in V1 unless blocked by a documented tradeoff), and **Could** (V1 nice-to-have, explicitly non-blocking for V1 Done).

---

## 2. Scope Boundary (V1 vs V2)

### 2.1 V1 in-scope summary (requirements level)

- Single heterogeneous SoC with an AP Linux domain (minimally modified vendor BSP) and an always-on RTOS sensing/control domain, paired with discrete self-routed DRAM and non-volatile storage.

- Wearable AMOLED touchscreen (~1.78" to 1.8") with tiered display ownership: rich Linux GUI when awake, and an always-on/low-power UI driven by the RT domain with the AP domain and external DRAM powered down.

- Continuous always-on PPG/SpO₂/HR, bipolar EDA, body temperature, and IMU motion tracking, plus on-demand 24-bit ECG and EMG with IMU-driven motion-artifact cancellation and general ESD protection on electrode inputs.

- BLE phone-tethered link for smartphone/cellular relay, GNSS L1 self-location, dual-band LoRa / S-band satellite fallback, and time-multiplexed radio coexistence. Wi-Fi hardware is present opportunistically and is not gated for V1.

- Single-cell LiPo battery with integrated BMS, charger, fuel gauge, cascaded software/hardware UVLO, multi-rail PMIC sequencing, a clean low-noise analog rail, and A1 PMIC `VSYS` discharge mitigation.

- Unsealed dev/bring-up dual-PCB stack (`30 × 30 mm` target) with a direct USB-C port for charging, flashing, data, and serial console.

### 2.2 V2 deferred summary

- Sealed, waterproof consumer enclosure and refined mechanical industrial design (no user-facing USB-C port).

- Cordless drop-on wireless charging plus wireless data sync/OTA over BLE and Wi-Fi (with hidden internal wired recovery).

- Full production Wi-Fi stack and integration (plus a potential cellular/LTE modem, under consideration for V2 and not yet confirmed).

- Custom Yocto Linux image tailored to BioNode and on-device ML inference.

- Staged defibrillation protection on electrode inputs, finalized skin-contact electrode materials, and optical bonding/cover glass touch tuning.

- Migration to `PCA9460BAUKZ` (A2 silicon) to remove the ER1 `VSYS` bleed workaround once stock is available.

### 2.3 Explicitly out of scope (for now)

- Cellular / LTE modem is excluded from V1 due to PCB/RF complexity, antenna volume, and power budget; LTE-dependent features go through the user's phone over BLE. Under consideration for V2 (not yet confirmed).

- Custom SiP or commercial SoM compute modules are excluded because a custom SiP is infeasible at personal-project scale and commercial SoMs exceed the `30 × 30 mm` envelope; discrete self-routed SoC and LPDDR4X are used instead.

- Magnetic pogo-pin dock is excluded from V1 because a pogo-to-USB dock adds mechanical complexity and cost (V1 uses direct USB-C; V2 targets wireless charging with internal recovery points).

- Waterproofing / IP sealing is excluded from the V1 dev/bring-up build.

- Formal medical regulatory certification (IEC 60601 / FDA) is out of scope; standards (`IEC 60601-2-27`, `ISO 80601-2-61`, `ISO 80601-2-56`, `IEC 80601-2-49`) are used as engineering design references only.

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
| **NFR-01** | **Must** | Form Factor | Fit electronics onto a two-board FPC-interconnected stack targeting `30 × 30 mm` (Compute PCB 8-layer HDI, Sensor PCB 6-layer) using discrete self-routed SoC and DRAM. |
| **NFR-02** | **Must** | Display Envelope | Display module footprint `< 40 × 40 mm` (~1.78" to 1.8" wearable AMOLED) with integrated display driver and capacitive touch. |
| **NFR-03** | **Should** | Battery Life | Target ~18 to 24 h mixed active use (with screen timeout and tiered always-on display) and ~2.5 to 3 day base-system floor (radios off) on a 1S LiPo (~500 to 800 mAh). |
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

This section records the current part selections and architecture satisfying Section 3 and can change as engineering progresses. Authoritative block-level details live in [Wearable BioNode.drawio](hardware/Wearable%20BioNode.drawio) and the subsystem docs under `docs/hardware/`.

### Compute, memory, and storage

- Single NXP i.MX 8ULP SoC (`MIMX8UD5DVK08SC`) with dual Cortex-A35 (800 MHz) AP domain, Cortex-M33F (216 MHz) RT domain with 768 KB Shared SRAM (SSRAM), and LPAV/Flex domain, split across a `30 × 30 mm` 8-layer HDI Compute PCB and a `30 × 30 mm` 6-layer Sensor PCB joined by an FPC interconnect.

- Samsung `K4U6E3S4AA-MGCL` (2 GB LPDDR4X, 4266 MT/s, FBGA-200) for external AP RAM.

- Infineon `S25FS512SDSBHB213` (512 Mbit / 64 MB QSPI NOR Flash on FlexSPI, XIP-capable) for RT-domain flash.

- FORESEE `FEMDNN064G-C9A61` (64 GB eMMC 5.1, FBGA-153) for AP managed storage, pending final BSP storage budget in `OD-05`.

### Sensing

- TI `ADS1292` (24-bit AFE) for on-demand ECG and EMG.

- ADI `MAX86141` optical AFE paired with `SFH 7015` (Red/IR LED), `CT DBLP31.12` (Green LED), and `SFH 2704A` (photodiode) for PPG/SpO₂/HR.

- ADI `AD5940BCBZ-RL7` for bipolar EDA/GSR, sharing electrodes with EMG through a TI `MUX509`.

- TI `TMP117` for body temperature.

- ST `LSM6DSV16X` IMU for motion tracking and artifact cancellation (QVAR not used in V1).

### Radios and RF

- NXP `IW610BUK/A1ZDIZ` (BLE / Wi-Fi 6 combo) on `USB1` sharing a 2.4 GHz front end with an external SAW filter.

- u-blox `MAX-M10S-00B-01` for GNSS L1 with external SAW filter, LNA, and passive 1575.42 MHz antenna (likely FPC).

- Semtech `LR1121` with a 32 MHz TCXO, per-band SAW filtering, and LC matching for dual-band LoRa / S-band satellite.

### Display

- Preliminary candidate is DisplayModule `DMGXO0178X3CA` (1.78" `368 × 448` AMOLED, `ICNA3311`/`CO5300` 1-lane MIPI-DSI, `CHSC5816` I2C on-cell touch); see [display.md](hardware/display.md) and `OD-01`.

- Always-on framebuffer runs from RTD internal Shared SRAM with APD and LPDDR4X powered down (memory budget and bus path detailed in [display.md](hardware/display.md) and [imx8ulp-memory-architecture.md](hardware/imx8ulp-memory-architecture.md)).

### Power

- NXP `PCA9460BUKZ` PMIC (A1 silicon) with stock OTP power-on sequencing and separate 1.0 V bucks for RTD (`VDD1V0_M33` / `PCA_BUCK_2`) and APD (`VDD1V0_A35` / `PCA_BUCK_3`).

- `VDD_DIG2` (LPAV) and shorted `VDD_DSI11` are re-homed to `VDD1V0_M33` so M33 can power only `PS11` (MIPI-DSI) + `PS13` (Display NIC/SRAM/DC Nano/GPU2D) while APD stays off (see [tiered-display-power.md](hardware/tiered-display-power.md) and [power-managment.md](hardware/power-managment.md)).

- Active `VSYS` discharge/bleed circuit to pull `VSYS < 200 mV` before USB re-application (ER1 mitigation).

- ADI `MAX17335X22+T` for integrated BMS, charging, fuel gauging, and software/hardware cascaded UVLO.

- 5.2 V boost converter feeding PMIC `LDO2`/`LDO3` and a TI `TPS7A2050PDQNR` (5 V 300 mA ultra-low-noise analog LDO); boost IC reconciliation (`TPS61020DRC` vs `TPS610333DRLR`) is tracked in `OD-04`.

- 1S LiPo battery targeting 500 to 750 mAh on an FPC connector (see [battery.md](hardware/battery.md)).

### Interface and OS

- Direct USB-C connector on `USB0` for charging, data, flashing, and serial console.

- NXP vendor Linux BSP (minimal modification) on Cortex-A35, and Zephyr RTOS with CMSIS-DSP on Cortex-M33F.

---

## 5. V1 Definition of Done (Exit Criteria)

V1 is considered **complete** when all of the following are demonstrated on assembled BioNode hardware (unsealed dev build):

- [ ] `DoD-01` Board powers up reliably from battery and USB-C; `MAX17335` charging, protection, fuel-gauge telemetry, and cascaded UVLO work as designed, and the `VSYS` bleed circuit recovers cleanly from immediate USB re-plug after UVLO (`ES_PCA9460` ER1).

- [ ] `DoD-02` Cortex-A35 boots the NXP Linux BSP from non-volatile storage with LPDDR4X stable and renders a responsive touchscreen GUI on the AMOLED panel.

- [ ] `DoD-03` Cortex-M33 (Zephyr) independently drives a low-power/always-on UI over 1-lane MIPI-DSI from internal Shared SRAM with Cortex-A35 (APD) and LPDDR4X powered down, and cleanly hands display ownership between RT and AP power states.

- [ ] `DoD-04` All biosignal channels (PPG/SpO₂/HR, bipolar EDA, body temperature, IMU, and on-demand ECG/EMG including `MUX509` switching) acquire verified waveforms on the Sensor PCB.

- [ ] `DoD-05` CMSIS-DSP running on Cortex-M33F demonstrates real-time filtering and IMU-driven motion-artifact cancellation on sensitive biosignal channels.

- [ ] `DoD-06` BLE connects to a paired smartphone and reliably transfers telemetry and emergency alert payloads.

- [ ] `DoD-07` GNSS acquires a valid position fix and the end-to-end emergency beacon flow is demonstrated (anomaly trigger → GNSS fix → BLE phone relay, plus terrestrial ISM LoRa packet transmission if populated, and either provisioned S-band satellite test or conducted bench RF verification per `OD-07`).

- [ ] `DoD-08` Time-multiplexed radio activity does not cause unrecoverable RF desense or corrupt analog biosignal baselines (no prohibitive RF rectification DC offset).

- [ ] `DoD-09` Direct USB-C supports repeatable charging, host data transfer, serial console, and firmware/OS flashing.

- [ ] `DoD-10` Active, tiered always-on display, and low-power sensing currents are measured and documented against the V1 battery-life targets (`NFR-03`) to inform V2 sizing.

---

## 6. V2 Scope (Deferred)

Items deliberately deferred to V2 to keep V1 bring-up tractable:

- Sealed, waterproof consumer wearable housing, industrial design, cover glass, optical bonding, enclosure-integrated touch tuning, and finalized consumer skin-contact electrode materials/mechanics.

- Removing the user-facing USB-C port in favor of drop-on wireless charging plus wireless data sync and OTA updates over BLE/Wi-Fi, while retaining a hidden internal wired recovery path (SWD/test points or service connector) for un-bricking.

- Full production Wi-Fi stack and integration (sync, OTA, direct network access) on the 2.4 GHz front end; a cellular/LTE modem is also under consideration for V2 (not yet confirmed).

- Staged defibrillation protection on electrode inputs (coarse clamp, leakage-limiting series resistance, fine bidirectional TVS clamp) alongside ESD protection.

- Migrating the PMIC to `PCA9460BAUKZ` (A2 silicon) once globally stockable, retiring the ER1 `VSYS` active discharge workaround.

- Custom purpose-built Yocto Linux image, on-device ML inference for biosignal analysis/anomaly detection, and RAM/storage capacity tuning grounded in V1 utilization measurements.

---

## 7. Risks and Mitigations

- Table is sorted by combined severity (`Critical` = High/High, `High` = High/Medium or Medium/High, `Medium` = Medium/Medium or Low/High).

- Status values are `Open` (mitigation not yet started or unverified), `Mitigating` (concrete mitigation actively underway), `Monitored` (mitigation implemented, tracking through bring-up/build), and `Closed` (retired and verified).

- A physical i.MX 8ULP EVK is prohibitively expensive (costing more than the custom BioNode V1 board itself) and is not a viable option. Going straight to custom V1 hardware introduces compounding debug risk because first-time Linux/Zephyr bring-up, LPDDR4X routing, custom panel drivers, and the novel tiered-display rail deviation are validated simultaneously (`R-11`). Thorough pre-layout paper/RM verification and hardware design-for-debug (0-ohm fallback straps, isolation resistors, test points) are therefore the primary pre-build mitigations.

| ID | Severity | Risk | Likelihood | Impact | Mitigation | Linked OD | Retire By / Gate | Status |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: | :--- | :--- |
| **R-02** | **Critical** | Tiered M33-driven MIPI-DSI and the `VDD_DIG2`/`VDD_DSI11` move to `VDD1V0_M33` are the most novel, least-proven parts of the design: moving `VDD_DIG2` conflicts with Sec 4.3.1 (`VDD_DIG2` / `VDD_DDR_PLL` tracking), no reference design drives DSI from M33 with AP down, and TRDC/XRDC SSRAM access plus `PCA_BUCK_2` load/noise are unverified. | High | High | Reconcile `VDD_DDR_PLL`, `VDDQX_AO`/`VDDQX` sequencing/DVFS, and TRDC/XRDC config thoroughly against `IMX8ULPRM` before schematic freeze; add 0-ohm jumper straps on Compute PCB so `VDD_DIG2`/`VDD_DSI11` can fall back to `VDD1V0_A35` (stock NXP rail) if M33 DSI fails during bring-up. | `OD-02` | Paper/straps before schematic freeze; retired at `DoD-03` | Open |
| **R-07** | **Critical** | Embedded Linux and heterogeneous software bring-up (bootloader, kernel, devicetree, DRM, Zephyr, and AMP power handoff) is a steep personal skill ramp with no prior software background and no EVK to practice on beforehand. | High | High | Use stock NXP vendor Linux BSP with minimal edits in V1; keep DSP on CMSIS-DSP initially; start time-boxed embedded Linux, devicetree, and Zephyr toolchain/build study before PCBs arrive; expose reliable USB-C flashing, UART console, and SWD on V1. | `OD-05` | Pre-board prep before PCB arrival; retired at `DoD-02` | Mitigating |
| **R-09** | **Critical** | No prior custom or FPC antenna design experience; physically fitting BLE/Wi-Fi, GNSS L1, terrestrial LoRa, and S-band satellite antennas with adequate isolation and keep-outs on `30 × 30 mm` is very tight, and the `IW610` RF front end is still preliminary. | High | High | Prefer proven pre-tuned off-the-shelf chip or FPC antennas over custom geometries where possible; enforce vendor ground-plane and keep-out rules; place pi-matching networks on every RF feed for VNA tuning; evaluate staging sub-GHz LoRa (`OD-07`) if keep-outs cannot fit all four bands; keep Wi-Fi non-gating. | `OD-07`, `OD-03` | Antenna & keep-out lock before layout freeze; retired at `DoD-06/07/08` | Open |
| **R-10** | **Critical** | Wearable ECG/EMG/EDA/RLD electrodes will likely need custom geometry and skin-safe materials/plating, which are difficult to fabricate and source at low MOQ and directly affect biosignal quality. | High | High | Lock V1 dev-acceptable electrode material, geometry, and vendor early (`OD-06`); validate candidate electrodes on dev boards before ordering the Sensor PCB; favor standard/machinable contact pads or off-the-shelf target contacts for V1 bring-up rather than waiting on custom consumer tooling; defer final consumer electrode polish to V2. | `OD-06` | Dev-board validated & vendor locked before Sensor PCB order; retired at `DoD-04` | Open |
| **R-03** | **High** | Preliminary `DMGXO0178X3CA` (`ICNA3311`/`CHSC5816`) has Zephyr support but no official NXP Linux DRM/touch driver, and bringing up undocumented panel init sequences and DSI timings from scratch (on Linux and/or M33) carries schedule risk. | High | Medium | Search for an ~1.8" AMOLED module with official NXP i.MX 8ULP Linux DRM/touch support; if keeping `DMGXO0178X3CA`, extract and verify full `CO5300`/`ICNA3311` init sequences and `CHSC5816` register map ahead of board arrival and time-box custom driver work. | `OD-01` | Module locked before Compute schematic start; retired at `DoD-02/03` | Open |
| **R-11** | **High** | Because the i.MX 8ULP EVK costs more than the V1 board itself and is not an option, hardware bugs, software bring-up, custom drivers, and tiered-display rail changes all show up simultaneously on custom V1 silicon, making cross-layer fault isolation difficult and raising Rev B respin likelihood. | High | Medium | Design V1 for layer-by-layer isolation and recovery: 0-ohm isolation/fallback straps (including `VDD_DIG2` fallback to `VDD1V0_A35`), generous probe test points on all rails/buses, accessible boot-mode straps, UART console, and SWD; verify power/clocks/boot before enabling Linux or DSI; budget schedule/cost for a Rev B spin if needed. | `OD-01`, `OD-02`, `OD-05` | DFD/straps locked before schematic freeze; retired at `DoD-01/02/03` | Mitigating |
| **R-14** | **High** | Runtime AMP coordination between Linux (A35) and Zephyr (M33), including inter-core messaging (RPMsg/mailbox), display-ownership handoff, shared-SSRAM cache coherency, and AP/RT power-state transitions, is complex and prone to subtle runtime bugs (distinct from general Linux ramp in `R-07`). | High | Medium | Keep V1 AMP handoff protocol minimal and explicit (single active display owner at a time, clean quiesce/flush before domain handoff); study NXP i.MX 8ULP RPMsg/AMP examples before board arrival; bring up static M33-only and A35-only display modes separately before attempting dynamic handoff. | `OD-02`, `OD-05` | Handoff design before firmware start; retired at `DoD-03` | Open |
| **R-01** | **High** | The `PCA9460BUKZ` A1 errata (`ES_PCA9460` ER1, requiring `VSYS < 200 mV` before USB re-application after UVLO) is certain because A2 silicon is out of stock globally; the risk is that the active `VSYS` bleed mitigation fails to discharge fast enough, draws too much standby current, or is defeated by pull-up back-feeding. | Medium | High | Design and LTspice-simulate a low-leakage active `VSYS` discharge/bleed circuit; audit every rail and pull-up for back-feeding paths into `VSYS`; bench-test immediate UVLO re-plug recovery during bring-up; migrate to A2 silicon in V2. | `OD-04` | Simulated & audited before schematic freeze; retired at `DoD-01` | Open |
| **R-04** | **High** | Co-located BLE, GNSS, and LoRa/S-band on a `30 × 30 mm` stack can couple into microvolt ECG/EMG/EDA front ends (creating RF rectification DC offsets) or desense GNSS/LoRa receivers. | Medium | High | Partition Compute vs. Sensor PCBs cleanly (`OD-03`), maintain solid reference planes, supply AFEs from the dedicated ultra-low-noise LDO (`TPS7A2050`), schedule radios via time-multiplexing, and include input RF filtering on AFE channels. | `OD-03` | Partitioning locked before schematic capture; retired at `DoD-08` | Open |
| **R-06** | **High** | Self-routing 4266 MT/s LPDDR4X and BGA fanout on an 8-layer HDI board inside `30 × 30 mm` without a SoM has tight SI, controlled-impedance, and fab tolerances. | Medium | High | Reference NXP `IMX8ULPHDG`, EVK reference schematics, and open-source `Pi.MX8` layout where they make engineering sense (evaluating tradeoffs for BioNode's `30 × 30 mm` stack rather than copying blindly); confirm fab HDI/via-in-pad capabilities and controlled-impedance stackup early. | None | Stackup & SI review before layout freeze; retired at `DoD-02` | Open |
| **R-08** | **High** | Pulling V2 features (wireless charging, Yocto, ML, defib) or non-gating `Could` items (Wi-Fi, Tensilica DSP) into the V1 critical path risks over-scoping and delaying working hardware. | Medium | High | Enforce this V1/V2 scope boundary and DoD strictly; treat `Could` items as post-DoD stretch work only. | None | Ongoing through V1 DoD | Mitigating |
| **R-12** | **Medium** | Using an unprotected 1S LiPo cell in a body-worn device relies entirely on the `MAX17335` BMS protection FETs, thermal sensing, and cascaded UVLO to prevent over-discharge, over-current, or unsafe charging. | Low | High | Review `MAX17335` protection schematic and FET sizing carefully; place NTC thermistor directly on the cell; verify charging, over-current, and UVLO cutoff on a current-limited bench supply before connecting a real LiPo cell. | `OD-04` | BMS review before schematic freeze; retired at `DoD-01` | Open |
| **R-05** | **Medium** | Low-stock and expensive discrete parts (`MIMX8UD5DVK08SC`, `K4U6E3S4AA-MGCL`, `PCA9460`, unprotected 500 to 800 mAh LiPo, custom electrodes) risk BOM churn or build delays. | Medium | Medium | Verify LCSC/JLC global stock early, pre-order long-lead silicon before freezing layout footprints, and keep alternate footprints/parts documented where feasible. | `OD-01`, `OD-04`, `OD-06` | Long-lead parts ordered before layout freeze | Mitigating |
| **R-13** | **Medium** | Packing the AP, LPDDR4X, radios, PMIC/boost, FPC interconnects, and an awkward watch-form-factor 500 to 750 mAh LiPo cell into a `30 × 30 mm` stack risks Z-height/footprint collisions or localized thermal hot spots. | Medium | Medium | Verify physical LiPo cell L x W x T dimensions (`OD-04`) and seated BGA/package heights against the enclosure stack height in 3D CAD before layout freeze; add thermal vias and copper pours under SoC, PMIC, boost, and RF PAs; measure board temperatures during V1 load testing. | `OD-03`, `OD-04`, `OD-06` | 3D clearance & cell fit checked before layout freeze; thermals verified at `DoD-10` | Open |
| **R-15** | **Medium** | Transmitting on licensed/satellite bands (`LR1121` S-band uplink) requires operator provisioning and regulatory compliance, so over-the-air S-band transmission for `DoD-07` may not be legally or practically available in V1. | Medium | Medium | Verify ISM band limits for BLE/Wi-Fi/terrestrial LoRa; confirm early whether S-band satellite operator access/provisioning is feasible for V1 (`OD-07`); if not, scope `DoD-07` S-band verification to conducted bench/attenuated RF testing rather than unlicensed over-the-air uplink. | `OD-07` | RF test plan & provisioning confirmed before RF layout freeze; retired at `DoD-07` | Open |

- Compute and Sensor PCB layout must not freeze until pre-layout gating risks and P0 decisions (`R-02`/`OD-02`, `R-03`/`OD-01`, `R-04`/`OD-03`, `R-01`/`OD-04`, `R-06`, `R-09`/`OD-07`, `R-10`/`OD-06`, `R-11`) have completed paper/schematic verification and required fallback/debug hooks are in place.

- Because BioNode is a personal project competing with ongoing academic and work commitments, intermittent bandwidth is a real stall risk alongside scope creep (`R-08`). Prioritize the highest-leverage risks first (`R-02` tiered display and `R-07`/`R-11` software + custom-hardware bring-up) and keep V1 bounded to the Must DoD items.

---

## 8. Open Decisions

| ID | Decision | Options | Blocks | Linked Risk | Priority | Target |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **OD-01** | Display module & Linux driver path | (A) Find ~1.8" AMOLED with official NXP i.MX 8ULP Linux DRM + touch drivers; (B) Lock `DMGXO0178X3CA` (`ICNA3311`/`CHSC5816`) and write custom Linux drivers. | Compute schematic, connector footprint, Linux UI bring-up | `R-03`, `R-11` | **P0** | Before Compute schematic start |
| **OD-02** | Tiered display power & SSRAM design | Reconcile `VDD_DDR_PLL` & `VDDQX_AO`/`VDDQX` sequencing/DVFS with `VDD_DIG2` on `VDD1V0_M33`, verify TRDC/XRDC SSRAM access and RTD panel control against `IMX8ULPRM`, and define 0-ohm fallback straps to `VDD1V0_A35` on Compute PCB (no EVK). | Power tree lock, Compute schematic & PCB layout | `R-02`, `R-11` | **P0** | Before Compute schematic freeze |
| **OD-03** | Two-board circuit-domain partitioning | Define exact placement of RF, digital, power, and analog blocks across Compute vs. Sensor PCBs and FPC interconnect pinout to prevent desense, RF rectification, and Z-clearance clashes. | HLD finalization, both schematics, FPC connector/cable selection | `R-04`, `R-09`, `R-13` | **P0** | Before schematic capture |
| **OD-04** | Power tree finalization | Complete IC load-current tally on `PCA9460BUKZ`, reconcile 5.2 V boost IC (`TPS61020DRC` vs `TPS610333DRLR`), finalize battery capacity and physical cell L x W x T fit, design/simulate ER1 `VSYS` bleed circuit, and verify `MAX17335` protection & cascaded UVLO. | Power schematic, mechanical stackup, BOM lock | `R-01`, `R-12`, `R-13`, `R-05` | **P0** | Before schematic capture |
| **OD-06** | Skin-contact electrode material, geometry, & sourcing | Choose V1 electrode material/plating (e.g. silver-plated titanium, gold-plated brass/stainless, or off-the-shelf target contacts), bottom/side contact geometry for ECG/EMG/EDA/RLD, and a low-MOQ sourcing path; validate candidate electrodes on dev boards prior to ordering the Sensor PCB. | Sensor PCB footprint/mechanics, analog front-end bring-up | `R-10`, `R-05`, `R-13` | **P0** | Dev-board validated before Sensor PCB order |
| **OD-05** | V1 Linux BSP & AP storage/RAM budget | Select exact NXP vendor BSP image and GUI stack; quantify RAM and eMMC storage requirements (confirming AP storage part/capacity) and prepare build/flash workflow ahead of hardware. | Software bring-up plan, AP storage lock | `R-07`, `R-11` | **P1** | Before V1 PCB arrival |
| **OD-07** | Dual-band LoRa RF staging, antennas, & S-band testability | (A) Populate both sub-GHz terrestrial LoRa and S-band satellite RF paths on `LR1121` in V1; (B) Stage S-band first and defer sub-GHz. Finalize pre-tuned FPC vs. chip antennas and keep-outs across all RF bands, and confirm S-band satellite operator provisioning/regulatory path vs. conducted bench RF verification for `DoD-07`. | RF schematic, board area budget, `DoD-07` test plan, HLD completion | `R-09`, `R-15` | **P1** | After processor subsystem lock |

---

## 9. References

- [Wearable BioNode.drawio](hardware/Wearable%20BioNode.drawio) (High-Level Diagram)

- [power-managment.md](hardware/power-managment.md) (Power architecture)

- [battery.md](hardware/battery.md) (Battery subsystem research, options, and FPC pinout notes)

- [tiered-display-power.md](hardware/tiered-display-power.md) (Tiered display power design decision)

- [display.md](hardware/display.md) (Display requirements, candidate, and plan)

- [imx8ulp-memory-architecture.md](hardware/imx8ulp-memory-architecture.md) (SoC memory architecture)

- [project-log.md](project-log.md) (Engineering decision log)

- [versioning-and-naming-convention.md](versioning-and-naming-convention.md) (Versioning and naming convention)

- `docs/hardware/external/docs-critical/` (Component datasheets and NXP reference docs)

---

## Revision history

| Version | Date | Author | Change | Reason |
|---|---|---|---|---|
| v1.0 | 2026-12-16 | Gugan | Initial controlled release under BioNode versioning convention; standardized `R-11` Rev B token | First formal V1 scope baseline |
| v1.1 | 2026-12-17 | Gugan | Switched compute-to-sensor interconnect from mezzanine to FPC and battery interface from 2-pin JST to FPC (`NFR-01`, Section 4, `R-13`, `OD-03`); added `battery.md` reference | Align V1 scope with FPC board-to-board and FPC battery architecture |
