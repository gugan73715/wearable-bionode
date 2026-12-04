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

- [ ] Resolve circuit-domain assignment between the two boards (RF vs digital vs analog placement)
- [ ] Read up on RF rectification into the analog sensor front end (analog CMOS, small/large signal analysis) and how to mitigate the resulting DC offset
- [ ] Settle OS choice for V1 (NXP vendor BSP vs alternatives) and learn how to calculate OS compute and memory requirements for i.MX 8ULP
- [ ] Decide between CMSIS-DSP on M33F vs using the dedicated DSP core
- [ ] Source and finalize LPDDR4x RAM (1 to 2 GB; shortlisted `W66DP2RQ`, `K4F8E3S4HD`, and `K4U6E3S4AA-MGCL`; currently expensive with scarce stock)
- [ ] Find an ~1.8" AMOLED MIPI-DSI touchscreen display with official NXP Linux DRM and touch driver support for i.MX 8ULP (`DMGXO0178X3CA` / `ICNA3311` lacks Linux DRM support)
- [ ] Finalize AP eMMC storage (`FEMDNN064G-C9A61` 64 GB eMMC 5.1 tentatively selected; revisit once OS requirements are finalized) and RT-domain SPI NOR Flash (leaning toward `S25FS512SDSBHB213`, 512 MB)
- [ ] Finish the High-Level Diagram (HLD) as remaining ICs are finalized
- [ ] Finish mapping all IC power rails and load currents in `docs/hardware/power-managment.md`, confirm a single `PCA9460B` PMIC is sufficient, and finalize `MAX17335X22+T` BMS/charger and software/hardware cascaded UVLO details
- [ ] Design `VSYS` active discharge / bleed circuit for `PCA9460BUKZ` (A1 silicon errata `ES_PCA9460` ER1: ensure `VSYS` < 200 mV before power-up with low standby drain and no back-feeding)
- [ ] Spend time on software and embedded Linux basics given no software background, before Linux bring-up

<details>
<summary>Closed Action Items (click to expand)</summary>

- [x] Select and verify sourcing for the SoC (2026-11-20, chose `MIMX8UD5DVK08SC` NXP i.MX 8ULP via JLC global sourcing)
- [x] Finish the 2026-11-20 SoC decision entry (2026-11-20, completed `MIMX8UD5DVK08SC` decision and sourcing details)
- [x] Evaluate SanDisk `SDADA4DR-64G` 64 GB eMMC option (2026-11-29, dropped: no official datasheet or SanDisk/WD documentation; sticking with Foresee `FEMDNN064G-C9A61` for now)
- [x] Spec BMS, charger, and fuel gauge IC (2026-12-02, selected `MAX17335X22+T` for integrated protection, charging, and fuel gauge)

</details>

## Context (pre-revamp architecture, for reference)

- MCU-only design: a single nRF (Nordic) microcontroller running everything in the real-time domain, no operating system
- RTOS/bare-metal firmware on Zephyr/nRF Connect SDK, with devicetree, SMF state machine, and zbus messaging as early priorities
- Biosignal sensing suite: 24-bit ECG/EMG, optical PPG/SpO2/HR, EDA, body temperature, and motion (IMU), with IMU-driven motion-artifact cancellation on the sensitive channels
- Staged ESD/defibrillation electrode protection: GDT coarse clamp, leakage-limiting series R, bidirectional TVS fine clamp
- Ag/AgCl electrode electrochemistry underpinning the sensing front end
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