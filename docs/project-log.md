# BioNode Project Log

Running daily log of design decisions, part choices, problems, and lessons.
Capture as you work. Reasoning and lessons inline are the point, not rigid structure.

**Project:** Wearable BioNode (v1 revamp)    
**Maintainer:** Gugan Sivakumar     
**Started:** 2026-11-13 (log started; project predates this)    

Conventions (optional tags for findability later):

- **Important:** flag a technical insight or lesson worth finding again.

- **Decision:** a choice made (part, approach, value) with the reasoning.

- **Mistake:** something done wrong and the correction, so it is not repeated.

## Open Action Items

- [ ] Resolve circuit-domain assignment between the two boards (RF vs digital vs analog placement, in progress)

- [ ] Read up on RF rectification into the analog sensor front end (analog CMOS, small/large signal analysis) and how to mitigate the resulting DC offset

- [ ] Settle OS choice for V1 (NXP vendor BSP vs alternatives) and learn how to calculate OS compute and memory requirements for i.MX 8ULP

- [ ] Find an ~1.8" AMOLED MIPI-DSI touchscreen display with official NXP Linux DRM and touch driver support for i.MX 8ULP (`DMGXO0178X3CA` / `ICNA3311` lacks official Linux DRM support, still kept as an option)

- [ ] Reconcile `VDD_DDR_PLL` (currently on `VDD1V0_A35`) and `VDDQX_AO`/`VDDQX` sequencing and voltage-tracking rules with `VDD_DIG2` moving to `VDD1V0_M33` (i.MX 8ULP datasheet Section 4.3.1)

- [ ] Validate tiered display on an i.MX 8ULP EVK: bring up MIPI-DSI from M33 with A35/APD powered down, verify minimal LPAV switches (`PS11` + `PS13`), Display SRAM framebuffer vs DDR gating, RTD panel control, and `PCA_BUCK_2` current/noise

- [ ] Simplify Sensor PCB electrode protection to ESD-only for V1 (defib protection deferred to V2) and update the HLD from magnetic pogo pins to direct USB-C

- [ ] Finish the High-Level Diagram (HLD) as remaining ICs are finalized (dual-band LoRa RF paths on `LR1121` upcoming after processor)

- [ ] Finish mapping remaining IC load currents in `docs/hardware/power-managment.md` (mostly done), confirm a single `PCA9460B` PMIC is sufficient, reconcile the 5.2 V boost IC (`TPS610333DRLR` vs `TPS61020DRC`), and finalize `MAX17335X22+T` BMS/charger and software/hardware cascaded UVLO details

- [ ] Design `VSYS` active discharge / bleed circuit for `PCA9460BUKZ` (A1 silicon errata `ES_PCA9460` ER1: ensure `VSYS` < 200 mV before power-up with low standby drain and no back-feeding)

- [ ] Spend time on software and embedded Linux basics given no software background, before Linux bring-up

<details>
<summary>Closed Action Items (click to expand)</summary>

- [x] Select and verify sourcing for the SoC (2026-11-20, chose `MIMX8UD5DVK08SC` NXP i.MX 8ULP via JLC global sourcing)

- [x] Finish the 2026-11-20 SoC decision entry (2026-11-20, completed `MIMX8UD5DVK08SC` decision and sourcing details)

- [x] Evaluate SanDisk `SDADA4DR-64G` 64 GB eMMC option (2026-11-29, dropped: no official datasheet or SanDisk/WD documentation; sticking with Foresee `FEMDNN064G-C9A61` for now)

- [x] Spec BMS, charger, and fuel gauge IC (2026-12-02, selected `MAX17335X22+T` for integrated protection, charging, and fuel gauge)

- [x] Source and finalize LPDDR4x RAM (2026-12-10, locked in Samsung `K4U6E3S4AA-MGCL`, 2 GB LPDDR4x)

- [x] Finalize AP eMMC storage and RT-domain SPI NOR Flash (2026-12-10, locked in Foresee `FEMDNN064G-C9A61` 64 GB eMMC 5.1 and `S25FS512SDSBHB213` 512 Mbit QSPI NOR Flash)

- [x] Decide between CMSIS-DSP on M33F vs using the dedicated DSP core (2026-12-10, starting V1 bring-up and testing with CMSIS-DSP on M33F, will test the dedicated DSP core later in V1)

</details>

## Context (pre-revamp architecture, for reference)

- MCU-only design: a single nRF (Nordic) microcontroller running everything in the real-time domain, no operating system

- RTOS/bare-metal firmware on Zephyr/nRF Connect SDK, with devicetree, SMF state machine, and zbus messaging as early priorities

- Biosignal sensing suite: 24-bit ECG/EMG, optical PPG/SpO2/HR, EDA, body temperature, and motion (IMU), with IMU-driven motion-artifact cancellation on the sensitive channels

- Staged ESD/defibrillation electrode protection: GDT coarse clamp, leakage-limiting series R, bidirectional TVS fine clamp

- Titanium electrodes with a conductive coating (such as silver) for the sensing front end

- Extensive LTspice work on supply/reference filtering, PDN design, and the protection network

- Three co-located radios (BLE, GNSS, dual-band LoRa including S-band satellite), each with per-band SAW filtering and LC matching, time-multiplexed for coexistence

- Emergency beacon: anomaly detection, GNSS self-location, and tiered alerting (BLE-to-phone relay, terrestrial LoRa, satellite fallback)

- Miniaturized wrist wearable on a dense mixed-signal board, two-board compute/sensor split joined by a mezzanine connector

- Personal passion project, pursued for learning and the engineering challenge, designed as if for commercialization as good practice

## Date: 2026-11-13 (Revamp Day)

- **Decision / MAJOR ARCHITECTURAL CHANGE:** moving from an MCU-class device to an application-processor-class one, targeting the tier of Apple, Samsung, and Google smartwatches rather than a simple MCU wearable. The earlier design was a single real-time MCU running everything with no OS. The revamp moves to a heterogeneous processor: an applications core running open-source Linux, plus a real-time core running an RTOS as the always-on sensing core, the same split those commercial smartwatches use (a rich AP alongside an always-on low-power domain).

- The applications domain adds a full Linux environment: substantially more compute, a real operating system with a filesystem, process model, and driver framework, external DDR memory, and managed storage, a different class of platform than a bare-metal MCU.

- **Important:** the cost is a large step up in complexity. On hardware, it brings in external DDR memory, a display interface, managed storage, and a multi-rail power architecture feeding the applications processor, all on a compact mixed-signal board alongside sensitive analog and multi-band RF. On software, it adds the entire embedded-Linux stack (bootloader, kernel, devicetree, BSP, graphics) on top of the RTOS firmware. It also opens a different class of problems: memory sourcing and cost, open-source driver support for the GPU and the display, and how the real-time and Linux domains share the display across power states.

- Started research on similar market options, specifically Apple / Samsung / Garmin watches. Focusing on high level: OS, processor, display, power management, etc.

- Looked into memory on popular options. DDR DRAM seems standard but often integrated as a SiP (Apple), not an option for me, and even a SoM will be too big. Going with external DDR DRAM; for storage, considering an eMMC.

- **Decision:** sticking with BLE, GNSS, and S-band LoRa for now. No LTE, mainly due to extra complexity and power budget. Probably going to use the user's phone to access any LTE-based features via BLE, similar to some Apple Watch models. Will consider LTE for V2.

- Circuit-domain assignment between boards still has problems to figure out. Reading up on circuit-domain coexistence, RF desense, etc.

- **Important:** never forget most things in the real world are nonlinear. RF on the analog sensor board can still cause problems due to rectification turning RF into a DC offset. Reading up on analog CMOS, small- and large-signal analysis.

- Looked through NXP's AP SoCs, some good options like the imx8ulp.

## Date: 2026-11-16

- Looking into open-source Linux-based OS for wearables. Need a rough idea of the OS to pin down processor requirements.

- There are some OS options but nothing concrete, and they all restrict SoC choice.

- **Decision:** going with a touchscreen GUI, possibly GPU-rendered.

- ML something for V2 maybe. But speccing memory and compute with that in mind.

- Sourcing the SoC is very difficult. Most have no stock on LCSC. Will likely have to use global sourcing.

- Likely going with imx7/8ulp; trying to find a version with stock and a decent price.

- **Decision:** considering a vendor BSP with very little modification for V1. NXP has good Linux support.

- Looked into a rough idea of the software architecture, to understand scope and what I am getting into. Good news: lots of documentation on running Linux on NXP SoCs, plenty of step-by-step guides. Bad news: still quite complicated for me with no software background. Will need to spend time on software basics.

- **Decision:** for RAM, LPDDR4x seems the best option for wearables, mainly low power and lower voltage helping power consumption; generally supported by NXP SoCs too. Apple uses 1-4GB depending on model. Targeting 1-2GB.

- Looked through LCSC for RAM; shortlisted two: W66DP2RQ (Winbond, 1GB LPDDR4/4x SDRAM) and K4F8E3S4HD (Samsung, 1GB LPDDR4 SDRAM). Package is standard at 200FBGA (about 10x15mm), big but no other option. RAM is crazy expensive and almost no stock.

- Spending time on the RAM datasheet to get an idea.

- Re-init the repo with a more detailed folder structure for proper documentation.

## Date: 2026-11-20

- **Decision:** Chose the MIMX8UD5DVK08SC NXP i.MX 8ULP SoC - 2 A-35 AP cores and 1 M33F RTOS core, can run linux and very good support for linux for nxp, ultra low power and designed for wearables, GPU, LPDDR4/4x controller, eMMC5.1 support, MIPI for display and most importantly it is not outrageously expensive and can source from JLC global sourcing.

- Looking into how to calculate the compute and requirments for a OS to run on a specific processor, need to spend some time on it.

- Looked into hardware vs firmware DSP, DSP core can run parallely with the main cores and use way less power but needs a full init and code for it adding software complexity. Will spend some more time on it to decide CMSIS-DSP or DSP core.

- Reading the imx linux user guide, a lot of step by step info there. Good documentation. One issue found so far: No info on downloading a image to NAND flash using uboot. They mainly support eMMC, SD and NOR Flash. 

- Found another RAM option: K4U6E3S4AA-MGCL - Samsung 2GB LPDDR4x SDRAM 4266 Mbps FBGA-200, 72CAD and little stock. Three RAM options so far.

## Date: 2026-11-23

- Research on display options, most market options seem to be use AMOLED seems to be because in AMOLED, each pixel emits its own light, thin and small form factor and higher quality image. Targetting around 1.8" AMOLED with MIPI-DSI and touch screen.

- Displaymodule.com has some good options: DMGXO0178X3CA - 1.78" 368×448 AMOLED MIPI/SPI, On-Cell Touch, ICNA3311. Specs look good but no touch or display driver firmware support for imx8ulp linux. 

- **Important:** Display driver IC ICNA3311 is same as CO5300 which has zephyr driver fimrware so really nice but no linux DRM driver. Cannot run on AP domain without custom fimrware.

- Will continue looking into display option, ideally i find something with nxp offical linux DRM support for imx8ulp

## Date: 2026-11-27

- Reference, apple watch uses 64/128 GB flash. Targeting around the same range but will not finalize until OS requirement is finalized.

- Two decent options: SDADA4DR-64G - Sandisk 64GB eMMC 5.1 BGA-254(11.5x13), 55 CAD, very little stock and FEMDNN064G-C9A61 - Foresee 64GB eMMC 5.1 FBGA-153(11.5x13), 38 CAD, decent stock. Specs mostly same but documentation and support on sandisk will be much better, need it especially since i am not a expert in memory. Leaning towards sandisk, worth the extra cost.

## Date: 2026-11-29

- Worked on high level diagram, added proccessor features and IC that has been specced out until now. Will take some time for a fully finished version

- SDADA4DR-64G - Sandisk 64GB eMMC is not a option cause there is no datasheet for it, very weird. No mention of the chip in sandisk or western dig. website, only available in a few retailers and all eMMC sandisk makes comes in FBGA-153 not 254 so really weird. Sticking with FEMDNN064G-C9A61 - Foresee 64GB eMMC for now, unless i can find something better.

- Started work on power managment design, mapping out all the power rails needed by each IC in a seperate doc and likely going to use PCA9460B PMIC for SoC since PMIC is made for it and very good docs on how to use it, recommended by NXP. There is some stock in LCSC and price is decent.

## Date: 2026-12-01

- Looking into FLASH for real time domain, likely going with a SPI NOR Flash targetting about 512MB to 1GB. S25FS512SDSBHB213 512MB SPI NOR Flash from infineon cypress this is what i was originally planning, already have a few in JLC Part library. May just stick to it.

- Learnt difference between cache and buffer, cache is used to make copies of data that is frequently needed and buffer is used to normalize speed difference between two components by temperorily storing the data and placing it close the component that operates at higher speed. Buffer is way faster and generally made using SRAM.

- Learnt what XIP is, executing from flash straight insted of copying it into RAM and then executing. imx8ulp can do XIP.

## Date: 2026-12-02

- Some work on HLD and specced out a BMS IC with Charging and fuel gauge - MAX17335X22+T, sort of made for wearables, full protection suite with charging, little expensive and some stock in LCSC but very integrated chip. Likely using this. Only PCA9460B as PMIC, i think that will be enough but need to work a few more details.

- Looked into how phones handle UVLO and still keep screen a bit on for dead battery icon, looks like the processor shuts down most systems a little before actual hardware UVLO and keep some things on until it hits hardware UVLO. Likely going to use the same software hardware cascaded UVLO.

## Date: 2026-12-03

- **Important / Decision:** In case of power cycle / dead battery, `VSYS` must drop below **200 mV** before power is reapplied via USB Charging, otherwise the internal `VINT` LDO can fail to initialize and stall power-up. It is a edge case, since this only a problem if the user plugs in charging almost immediately after UVLO gets triggered. A2 silicon (`PCA9460BAUKZ`) is out of stock everywhere (even JLC global sourcing), going to add a `VSYS` active discharge / bleed path. I will try to keep leakage current to minimmum while balancing low discharge time. Also need to make sure something else like a pull up is not leaking current into VSYS and holding the voltage up

- Replaced `PMIC.md` with `docs/hardware/power-managment.md` and mapped out the main power rail table (`PCA9460BUKZ` bucks/LDOs plus `TPS610333DRLR` 5 V boost) along with most of the i.MX 8ULP processor supply pins (load currents still need to be filled in).

- Updated the HLD, looked through some lipo options, ideally need unprotected cell and seems like we can get a 500-750 mAh lipo of around 40 * 40mm size but sourcing is very difficult, need spedn some time on it.

- **Decision:** Going with MAX17335 replacing the standalone `BQ27426YZFR` fuel gauge and `MAX77654` PMIC, it takes care of BMS, fuel gauge and charging for the Lipo. Main PMIC is just PCA9460 plus `TPS610333DRLR` 5V boost for any 5V needs and supply for 3V3 rails so we can do 2.8V UVLO

## Date: 2026-12-04

- Big HLD update: swapped out the old 1.3" PMOLED (`SH1107`) for the 1.7" MIPI AMOLED with touch (`DMGXO0178X3CA*`) on 1-lane MIPI-DSI, added bus labels (`LPDDR4x`, `eMMC 5.1`, `QSPI (FlexSPI)`), added `PCA9460BUKZ` PMIC block details, and drew out the power rail connections (`VBAT`, `VSYS_IN`, `VDD5V0_SYS`, `VDD1V8_SYS`, `VDD1V0_M33`, `VDD1V0_A35`, `VDD1V1_DDRQX`, `VDD0V6_DDRQ`, `VDD3V3_SYS`, `VDD3V3_eMMC`, `VDD3V0_BAT`) between the BMS, boost, PMIC, and i.MX 8ULP.

## Date: 2026-12-07

- Swapped the old Pi filter block on the sensor board to a 5 V 300 mA ultra-low-noise LDO (`TPS7A2050PDQNR`) fed from the 5.2 V boost rail so the analog front end gets a clean 5 V rail. 
**Learning Lesson:** Avoid ferrite beads as much as possible, if you need a clean rail for sensitive applications then just use a dedicated low noise LDO, TI has a good series. A clean source is better than a filtered rail.

- Updated the boost rail from 5.0 V to 5.2 V by changing boost IC to `TPS61020DRC`, 5.2 V 0.7 A cause the previous one only had either 4.8V or 5.5V version. Need atleast 5.15V for the low noise LDO and 5.5V is max limit for a few chips so not preferred.

- **Decision:** Changed the bipolar EDA/GSR AFE on the HLD from `MAX30001` to `AD5940BCBZ-RL7`, and added an EDA-on-smartwatches reference article under `reference-resources/`.

- Starting search for a WiFi / BLE IC, ideally from NXP and made for i.MX8, two major options are `IW610` and `IW612`, looks okay but need to spend soem time it.

- Found a very beutiful open source i.MX8 SoM `Pi.MX8` reference design. Reading up on it, will use it in my design.

- Cleaned up the GNSS front-end blocks and wired 4-pin magnetic pogo pins (`VBUS`, `D+`, `D-`, `GND`) to `USB0` on the HLD.

## Date: 2026-12-09

- Added the datasheets for Samsung `K4U6E3S4AA-MGCL` (2 GB LPDDR4x) and Foresee `FEMDNN064G-C9A61` (64 GB eMMC 5.1) into `docs/hardware/external/docs-critical/`. Likely using them but not fully confirmed.

- Looked into antenna options for all RF things, easiest implementation will be chip antenna but it is very sensitive to tuning and effeincy is avg, looks apple uses antenna etched into its chassis, very cool. Considering flex antennas. Need to spend some time on these.

- Major HLD cleanup and additions: added the NXP `IW610BUK/A1ZDIZ` (2.4 GHz Wi-Fi 6 / BLE) combo IC (Prelimenary, not locked) on `USB1` with external SAW filter and 2.4 GHz passive chip/flex antenna (replacing the old BLE-only antenna block), wired power rails (`VDD1V8_SYS`, `VDD3V3_SYS`, `VDD1V1_DDRQX`, `VDD0V6_DDRQ`) to the SDRAM, eMMC, and display blocks.

## Date: 2026-12-10

- Put together a proper V1 vs V2 scope doc (`docs/scope.md`) with both subsystem scope and consumer-facing feature scope so I have clear seperation of what is in V1 and what in V2. V1 is strictly a functional AP-class dev/bring-up build (unsealed), and V2 is the sealed consumer wearable with wireless charging, custom Yocto image, ML, and full Wi-Fi. Added links to the new docs from `README.md`.

- **Decision:** Locked in the memory and storage parts for V1: Samsung `K4U6E3S4AA-MGCL` (2 GB LPDDR4x) for RAM, Foresee `FEMDNN064G-C9A61` (64 GB eMMC 5.1) for AP storage, and `S25FS512SDSBHB213` for RT-domain QSPI NOR Flash (it is 512 Mbit / 64 MB, fixing my earlier 512 MB note).

- **Decision:** Cut a few things out of V1 to keep bring-up realistic:
  - Going with a direct USB-C connector in V1 instead of magnetic pogo pins (pogo dock adds cost and mechanical complexity, and V1 is not sealed anyway). V2 removes user-facing USB-C for wireless charging while keeping internal wired recovery.
  - Dropping defibrillation protection from V1; going with general ESD protection only on the electrode inputs and pushing staged defib protection to V2.
  - Wi-Fi on `IW610` will be tested in V1, but getting it fully working is not a V1 milestone.
  - Initial DSP bring-up and testing will use CMSIS-DSP on the M33F; will still test out the dedicated DSP core later in V1.

- **Important / Decision:** Worked through the tiered display power architecture and documented it in `docs/hardware/tiered-display-power.md`. Under the default PCA9460 power tree for i.MX 8ULP, `VDD_DIG2` (LPAV domain) and `VDD_DSI11` (must be shorted to `VDD_DIG2` when used) are powered off the A35/APD 1.0 V buck, which would break the always-on M33 display tier since you could not drive MIPI-DSI without waking Linux. Re-homed `VDD_DIG2` and `VDD_DSI11` to the M33/RTD 1.0 V buck (`VDD1V0_M33`) in `docs/hardware/power-managment.md` as a deliberate deviation from the default mapping. LPAV is documented to work with either RTD or APD and has internal per-block switches (`PS7` to `PS13`), so the heavy blocks (3D GPU, Hi-Fi4, DDR controller if framebuffer fits in Display SRAM, MIPI CSI) can stay gated off while M33 drives MIPI-DSI (`PS11` + `PS13`, noting `GPU2D` shares `PS13`).

- **Important:** While pulling the Section 4.3.1 power-on sequencing rules from the i.MX 8ULP datasheet for the tiered display doc, caught a constraint that still needs sorting out: `VDD_DIG2` must be powered together with `VDD_DDR_PLL` and kept at the same voltage level during operation, and `VDDQX_AO`/`VDDQX` must come up together with or after them. `VDD_DDR_PLL` is still sitting on `VDD1V0_A35` in `docs/hardware/power-managment.md`, so I need to reconcile that rail next before locking the power tree, and validate M33-only MIPI-DSI bring-up on an 8ULP EVK before board layout.

## Date: 2026-12-11

- Confirmed that 64MB NOR flash is more than enough for RTD, zephyr only needs couple of MB.

- Added display and memory architecture docs, mapping out tiered display plan and spending some time on memory architecture of i.MX8ULP. Reference manual is very detailed

- Confirmed that LPAV can access the SSRAM which we can be used as framebuffer memory and run the display without LPDDR.

- Calculated headroom left for RTD and other LPAV blocks if displays fully runs using internal SSRAM, seems good headroom.

- Still need to confirm TRDC and XRDC defualt config post boot to confirm whether i need to reconfigure TRDC to give LPAV access to SSRAM.
