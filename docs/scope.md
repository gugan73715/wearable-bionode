# BioNode Scope (V1 vs V2)

**Project:** Wearable BioNode  
**Updated:** 2026-12-10

This document defines the V1/V2 boundary for Wearable BioNode; the line is deliberate and exists to resist pulling V2 features into V1 (over-scoping is a named project risk).

## Guiding principle

- **V1:** Functional AP-class dev and bring-up build that proves the heterogeneous architecture end to end (not sealed, not consumer-polished).
- **V2:** Consumer-ready sealed wearable with wireless charging, refined mechanical form, and a custom Linux image.

## V1 scope (in)

### Features (consumer perspective)
- **Touchscreen smartwatch UI:** Wearable AMOLED touchscreen interface on Linux, with a low-power/always-on display mode (pending M33 DSI verification) and screen timeout targeting all-day battery life (about 18 to 24 h mixed use).
- **Continuous and on-demand biosignal tracking:** Always-on sensing for heart rate and blood oxygen (PPG/SpO2), electrodermal activity (EDA), body temperature, and motion (IMU), plus on-demand ECG and EMG capture with motion-artifact cancellation.
- **Emergency beacon:** Anomaly detection paired with GNSS self-location and tiered emergency alerting: BLE relay through a paired phone first, with terrestrial LoRa and S-band satellite fallback when out of phone/cellular reach.
- **Phone-tethered connectivity:** Connects to a smartphone over BLE to access internet and cellular/LTE-dependent features (no standalone cellular on the watch).
- **Wired charging and updates (dev form):** Direct USB-C charging, data transfer, and firmware/OS updates on an unsealed dev build (not waterproof, not consumer-polished).

### Architecture
- Single NXP i.MX 8ULP SoC (`MIMX8UD5DVK08SC`) with heterogeneous cores: dual Cortex-A35 (800 MHz) running open-source Linux with a touchscreen GUI, and Cortex-M33F (216 MHz) running an RTOS as the always-on sensing core.
- Two-board stack joined by a board-to-board mezzanine connector: Compute PCB (target 30x30 mm, 8-layer HDI) and Sensor PCB (target 30x30 mm, 6-layer).

### Memory and storage
- Self-routed external LPDDR4X DRAM (no SoM): Samsung `K4U6E3S4AA-MGCL` (2 GB LPDDR4X, 4266 MT/s, FBGA-200).
- AP managed storage: FORESEE `FEMDNN064G-C9A61` (64 GB eMMC 5.1, FBGA-153; SanDisk `SDADA4DR-64G` dropped).
- RT-domain flash: `S25FS512SDSBHB213` (512 Mbit / 64 MB QSPI SPI NOR Flash on FlexSPI, XIP capable).

### Sensing
- 24-bit ECG/EMG (`ADS1292`, on-demand ECG), optical PPG/SpO2/HR (`MAX86141` with `SFH 7015`, `CT DBLP31.12`, and `SFH 2704A`), EDA (`AD5940BCBZ-RL7`, sharing electrodes with EMG via `MUX509`), body temperature (`TMP117`), and motion/IMU (`LSM6DSV16X` with QVAR).
- IMU-driven motion-artifact cancellation on sensitive biosignal channels.
- General ESD protection on electrode inputs only (no defibrillation protection in V1; simplify the earlier 3-stage ESD/defib network for V1).

### Radios and RF
- BLE via NXP `IW610BUK/A1ZDIZ` (BLE/Wi-Fi 6 combo sharing the 2.4 GHz front end). Wi-Fi hardware is present at near-zero added cost; Wi-Fi will be tested in V1, but getting it fully working is NOT a V1 milestone.
- GNSS L1 (`u-blox MAX-M10S-00B-01`) with external SAW filter, LNA, and passive 1575.42 MHz chip antenna.
- Dual-band LoRa including S-band satellite (`Semtech LR1121` with 32 MHz TCXO), per-band SAW filtering and LC matching (upcoming focus after processor subsystem).
- Time-multiplexed radio coexistence supporting the emergency beacon flow (anomaly detection, GNSS self-location, BLE-to-phone relay, terrestrial LoRa, and S-band satellite fallback).

### Display
- Wearable AMOLED (~1.78" to 1.8"), 1-lane MIPI-DSI with integrated touch (final module open; targeting a panel with official NXP Linux DRM and touch driver support for i.MX 8ULP).
- Leaning toward tiered display ownership: always-on/low-power UI on the RT (M33/Zephyr) domain and rich GUI on Linux (A35), sharing the panel by power state (pending hardware/driver verification).

### Power
- NXP `PCA9460BUKZ` PMIC (A1 silicon) using its recommended default power-on sequence matched to i.MX 8ULP (no custom sequencing changes). Two separate 1.0 V bucks: `VDD1V0_M33` (`VDD_DIG0`) for the RT domain and `VDD1V0_A35` (`VDD_DIG1`) for the AP domain.
- `VDD_DIG2` (AVD) and `VDD_DSI11` (MIPI-DSI 1.0 V) are mapped to `VDD1V0_M33` in `docs/hardware/power-managment.md` (an intentional deviation from the default rail assignment so M33 can support a tiered display while A35 is off).
- Active `VSYS` discharge/bleed circuit to mitigate `PCA9460BUKZ` A1 errata (`ES_PCA9460` ER1: ensure `VSYS` drops below 200 mV before reapplying USB power).
- Integrated BMS, charger, and fuel gauge (`MAX17335X22+T`) with planned software/hardware cascaded UVLO.
- 5.2 V boost converter (feeding PMIC LDO2/LDO3 and the analog 5 V LDO `TPS7A2050PDQNR`; power tree mostly done, boost part reconciliation open).
- 1S LiPo battery (~500 mAh target; HLD notes 500 to 800 mAh on 2-pin JST). Rough battery estimate: about 18 to 24 h mixed use with screen timeout and tiered display; about 2.5 to 3 day base-system floor with radios off.

### Interface and charging
- Direct USB-C connector on the device for charging, data, serial console, and flashing.
- No pogo-pin dock and no waterproof/ingress sealing (a direct USB-C opening is acceptable for a V1 dev/bring-up build).

### OS and software
- AP domain (Cortex-A35): NXP vendor Linux BSP / off-the-shelf Linux image with minimal modification.
- RT domain (Cortex-M33F): RTOS (Zephyr direction) for always-on sensing and low-power state control.
- Real-time biosignal DSP: initial bring-up and testing will use CMSIS-DSP on the Cortex-M33F; the dedicated Tensilica DSP core will be tested later in V1 as a secondary step.

## V2 scope (deferred to V2)

### Features (consumer perspective)
- **Sealed everyday wearable:** Waterproof, consumer-polished enclosure with no user-facing USB-C port, refined cover glass/display integration, and finalized skin-contact electrodes.
- **Cordless charging and wireless updates:** Drop-on wireless charging plus wireless data sync and OTA updates over BLE and Wi-Fi.
- **Full Wi-Fi connectivity:** Production Wi-Fi support for faster syncing, OTA updates, and direct network access beyond BLE phone relay.
- **On-device ML insights:** Local machine-learning inference on the watch for smarter biosignal analysis and anomaly detection.
- **Enhanced electrode protection:** Added defibrillation protection alongside ESD protection for a commercial-grade safety margin.
- **Polished smartwatch experience:** Custom, purpose-built Linux OS (Yocto) tailored to BioNode instead of a minimally modified vendor BSP image.

### Architecture
- Sealed consumer enclosure and mechanical industrial design (deferred so V1 validates electrical and software bring-up first).

### Memory and storage
- Memory and storage capacity tuning for custom OS footprint or on-device ML workloads (deferred until V1 measurements establish real utilization).

### Sensing
- Staged defibrillation protection on electrode inputs (GDT coarse clamp, leakage-limiting series resistor, bidirectional TVS fine clamp) (deferred from V1 to reduce analog front-end complexity and board area during bring-up).
- Finalized consumer electrode materials and mechanical skin-contact integration (deferred until V1 validates the analog front end).

### Radios and RF
- Full production Wi-Fi support and integration (such as OTA updates and data sync) on the existing `IW610` 2.4 GHz combo front end (V1 only tests Wi-Fi opportunistically without gating V1 completion).

### Display
- Consumer cover glass, optical bonding, and enclosure-integrated touch tuning (deferred to keep V1 focused on proving MIPI-DSI bring-up and tiered display architecture).

### Power
- Wireless charging receiver and coil integration (deferred to avoid extra thermal, mechanical, and RF/analog coexistence risk in V1).
- Migration to `PCA9460BAUKZ` (A2 silicon) if stock becomes available, removing the ER1 `VSYS` bleed workaround (deferred due to current global stock unavailability).

### Interface and charging
- Remove the user-facing USB-C connector to achieve a sealed consumer form factor; rely on BLE (and optionally Wi-Fi) for data transfer and OTA updates.
- Retain an internal wired recovery path (SWD/test points or hidden service connector) because BLE and Wi-Fi cannot un-brick a non-booting device.

### OS and software
- Custom Yocto Linux image tailored to BioNode (deferred until the NXP vendor BSP proves the platform end to end).
- On-device ML inference (memory and compute are specced to keep ML viable, but models and runtime integration are deferred to V2).

## Explicitly out of scope (for now)

- **Cellular / LTE modem:** Excluded from both V1 and V2 currently due to PCB/RF complexity, antenna volume, and power budget. LTE-dependent features are accessed through the user's phone over BLE; LTE is reconsidered only for V2+.
- **Custom SiP or commercial SoM:** A custom SiP is infeasible at personal-project scale and commercial SoMs exceed the 30x30 mm envelope; discrete self-routed SoC and LPDDR4X are used instead.
- **Magnetic pogo-pin dock:** Excluded from V1 because a pogo-to-USB dock adds mechanical complexity and cost (V1 uses direct USB-C; V2 targets wireless charging with internal recovery points).
- **Waterproofing / IP sealing in V1:** Explicitly excluded from the V1 dev/bring-up build.
- **Formal medical regulatory certification (IEC 60601 / FDA):** Medical standards (`IEC 60601-2-27`, `ISO 80601-2-61`, `ISO 80601-2-56`, `IEC 80601-2-49`) serve as engineering references only, not a formal certification deliverable.

## Open scope decisions (not yet decided)

- **Display module and Linux driver support (`ICNA3311` / `CHSC5816`):** `DMGXO0178X3CA` (`ICNA3311`/`CO5300`, touch `CHSC5816`, Zephyr-supported but lacking official NXP Linux DRM/touch drivers) remains an option; decide between selecting an ~1.8" AMOLED MIPI-DSI module with official NXP Linux DRM/touch support for i.MX 8ULP vs taking on custom Linux driver work.
- **M33 driving MIPI-DSI:** Confirm Cortex-M33 software and hardware bring-up for driving the MIPI-DSI panel while A35 is powered down (`VDD_DIG2` and `VDD_DSI11` are now mapped to `VDD1V0_M33` in `docs/hardware/power-managment.md` to enable this).
- **Two-board circuit-domain partitioning (in progress):** Finalize how RF, digital, power, and analog blocks split across the Compute and Sensor PCBs to avoid RF desense and RF rectification into the analog biosignal front ends.
- **V1 ESD-only electrode protection:** Finalize the simplified ESD-only protection circuit that replaces the 3-stage GDT/R/TVS defib stage on the Sensor PCB.
- **V1 Linux BSP configuration and resource budget (in progress):** Select the exact NXP vendor BSP image/GUI stack for V1 and quantify its RAM, flash, and compute requirements.
- **Power tree finalization (mostly done):** Finish the remaining details in `docs/hardware/power-managment.md` (final IC load current tally on `PCA9460BUKZ`, reconciling the 5.2 V boost IC `TPS610333DRLR` vs `TPS61020DRC`, final battery capacity, and the ER1 `VSYS` bleed circuit).
- **Dual-band LoRa RF paths in V1 (upcoming focus after processor):** Confirm whether V1 populates both sub-GHz terrestrial LoRa and S-band satellite RF front ends on `LR1121` (the HLD currently only shows the S-band antenna path) or stages one band first.
