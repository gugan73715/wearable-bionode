# Tiered Display Power Architecture (i.MX 8ULP)

**Status:** Draft  
**Date:** 2026-12-10  
**Summary:** Re-homes `VDD_DIG2` (LPAV) and `VDD_DSI11` from the A35/APD 1.0 V buck to the M33/RTD 1.0 V buck so BioNode can drive an always-on MIPI-DSI display from the Cortex-M33 while the Cortex-A35/Linux domain stays powered down.

## Goal

- Run a rich Linux GUI on the Cortex-A35 Application Domain (APD) when active, while running a low-power/always-on watchface and simple UI on the Cortex-M33 Real-Time Domain (RTD).

- Keep the A35/APD powered down during the always-on display tier so the display can stay active without waking Linux.

- Treat this tiered display split as a primary battery-life mechanism for BioNode's MIPI-DSI AMOLED display.

![Figure 1: NXP i.MX 8ULP block diagram showing Application domain, LPAV/flex domain, and Real-time domain](images/tiered-display-power/imx8ulp-block-diagram.png)

## Problem

- Under the default NXP PCA9460 PMIC recommended implementation for i.MX 8ULP, `VDD_DIG2` (and `VDD_DSI11` / `MIPI_DSI11`, which must be shorted to `VDD_DIG2` when used) is sourced from the same 1.0 V buck as the A35/APD core rail (`VDD_DIG1`).
  - `VDD_DIG0`: Cortex-M33 / Real-Time Domain (RTD) core supply.
  - `VDD_DIG1`: Cortex-A35 / Application Domain (APD) core supply.
  - `VDD_DIG2`: Low Power Audio Video (LPAV) domain core supply.

- `VDD_DIG2` powers the LPAV domain, which houses the MIPI-DSI controller alongside the display controllers, GPU, DDR controller, Hi-Fi4 DSP, and MIPI-CSI.

- **Consequence:** With the default power tree, the MIPI-DSI block only receives power when the APD/A35 rail is up. Driving the display requires waking the entire Linux application processor, breaking the RTD always-on display tier.

![Figure 2: NXP datasheet note requiring MIPI_DSI11 to be shorted to VDD_DIG2 when used](images/tiered-display-power/mipi-dsi11-shorted-to-vdd-dig2.png)

![Figure 3: i.MX 8ULP power-on sequence timing diagram showing VBAT, RTD, APD, and LPAV rails including DIG0/1/2 and MIPI/DSI](images/tiered-display-power/imx8ulp-power-on-sequence-diagram.png)

## Solution

- Re-home `VDD_DIG2` (and `VDD_DSI11`, which rides with it) from the A35/APD 1.0 V buck (`VDD1V0_A35` / `PCA_BUCK_3`) to the M33/RTD 1.0 V buck (`VDD1V0_M33` / `PCA_BUCK_2`).

- This allows the RTD to power the LPAV domain and MIPI-DSI controller independently while the A35/APD rail is powered down.

- The 1.8 V MIPI supply (`VDD_DSI18`) is sourced from the always-on 1.8 V system rail (`VDD1V8_SYS`) by default (not core-gated to A35), so its source rail requires no change.

## Why it works

### LPAV domain works with RTD

- NXP explicitly documents the LPAV domain as optimized to work with either the Real-Time Domain or the Application Domain, and optionally power-gated when multimedia is not needed.

- The LPAV domain and MIPI-DSI controller are therefore not inherently tied to the A35/APD being awake.

![Figure 4: NXP LPAV domain documentation note confirming operation with either RTD or APD](images/tiered-display-power/lpav-domain-rtd-apd-note.png)

### Per-block power gating inside LPAV

- `VDD_DIG2` feeds individual internal power switches (`PS7` through `PS13`) across LPAV blocks, so powering `VDD_DIG2` does not force the entire LPAV domain on:
  - `PS7`: 3D GPU
  - `PS8`: Hi-Fi4 Complex
  - `PS9`: DDR Controller (with control link to DDR PHY)
  - `PS10`: PXP and EPDC
  - `PS11`: MIPI DSI
  - `PS12`: MIPI CSI
  - `PS13`: Display NIC, Display SRAM, DC Nano, and GPU2D

- The always-on display tier can enable only the required display switches (`PS11` for MIPI DSI and `PS13` for Display NIC, Display SRAM, and DC Nano; note `GPU2D` shares `PS13`) while keeping `PS7` (3D GPU), `PS8` (Hi-Fi4), `PS9` (DDR Controller, if framebuffer fits in Display SRAM), `PS10` (PXP/EPDC), and `PS12` (MIPI CSI) gated off, preserving low power.

![Figure 5: LPAV per-block power switches (PS7 to PS13) sourced from VDD_DIG2](images/tiered-display-power/lpav-per-block-power-switches.png)

### Power sequencing

- By default, `VDD_DIG0`, `VDD_DIG1`, and `VDD_DIG2` ramp at the same step in the i.MX 8ULP power-on sequence, so moving `VDD_DIG2` to the RTD buck preserves its power-on sequence position.

- `MIPI_DSI18` and `MIPI_DSI11` have no strict ordering constraint relative to other rails beyond shorting `MIPI_DSI11` to `VDD_DIG2` when used.

- **Sequencing constraint to reconcile:** Per Section 4.3.1 of the i.MX 8ULP datasheet (shown below), `VDD_DIG2` must be powered together with `VDD_DDR_PLL` and kept at the same voltage level during system operation, and `VDDQX_AO` and `VDDQX` must be powered together with or after `VDD_DIG2` and `VDD_DDR_PLL`. This dependency is tracked in Open items below because `VDD_DDR_PLL` is currently still mapped to `VDD1V0_A35` in `docs/hardware/power-managment.md`.

![Figure 6: NXP i.MX 8ULP Section 4.3.1 power-on sequencing rules for RTD, APD, and LPAV supplies](images/tiered-display-power/imx8ulp-power-on-sequencing-rules.png)

### Current margin and rail noise

- `VDD_DIG2` is a supply input whose source buck is a board-level assignment. Both 1.0 V PMIC bucks (`PCA_BUCK_2` and `PCA_BUCK_3`) are rated around 1 A.

- Because the M33/RTD load is light, the RTD 1.0 V buck has more unused current headroom to absorb the added `VDD_DIG2`/LPAV active display load.

- **Secondary consideration:** Adding display-controller switching activity onto the previously quiet RTD rail introduces a PDN/noise coupling consideration to monitor (not a blocker).

## Deviation note

- This architecture deliberately deviates from the NXP PCA9460 recommended default power tree on the `VDD_DIG2` (and shorted `VDD_DSI11`) rail assignment only, moving it from the APD 1.0 V buck (`VDD1V0_A35`) to the RTD 1.0 V buck (`VDD1V0_M33`) to enable an always-on RTD display tier.

- All other PCA9460 rails and power-on sequencing steps remain at the stock NXP recommendation.

- BioNode owns full verification of this single-rail reassignment (including `VDD_DDR_PLL` tracking, current budget, rail noise, and EVK bring-up).

## Open items / to verify

- [ ] **Reconcile `VDD_DDR_PLL` and DDR IO sequencing with `VDD_DIG2`:** Section 4.3.1 requires `VDD_DIG2` and `VDD_DDR_PLL` to be powered together and kept at the same voltage level during operation, with `VDDQX_AO`/`VDDQX` powered together with or after them. Confirm whether `VDD_DDR_PLL` must also move from `VDD1V0_A35` to `VDD1V0_M33` in [power-managment.md](power-managment.md), and verify `VDDQX_AO`/`VDDQX` sequencing and DVFS voltage-tracking rules when A35 is off.

- [ ] **Verify minimal LPAV block set and RTD interconnect path:** Define the exact minimal LPAV block set required for always-on display (expected `PS11` MIPI DSI + `PS13` Display NIC, Display SRAM, DC Nano; note `GPU2D` shares `PS13`) and confirm M33 can access them over the Display NIC/fabric with APD powered down (check for any implicit APD dependency).

- [ ] **Check Display SRAM framebuffer vs DDR gating:** Verify whether the always-on framebuffer can reside in LPAV Display SRAM so the DDR Controller (`PS9`) and external LPDDR4X can stay gated off in the lowest always-on tier.

- [ ] **Confirm RTD control of panel-side power and control signals:** Verify that panel supplies (`IOVCC`, `VCI`, `VBAT`, `TP_VDD`), `VDD_DSI18` load-switch gating (`PCA_LSW3` in `power-managment.md`), `VCI_EN`, reset, and backlight/brightness are controllable from the RTD so M33 can bring up the panel end to end.

- [ ] **Validate on an i.MX 8ULP EVK before board layout:** Bring up MIPI-DSI and drive the display panel from Cortex-M33 with Cortex-A35/APD held powered down.

- [ ] **Verify RTD 1.0 V buck current and noise:** Confirm `PCA_BUCK_2` (~1 A) covers worst-case M33 + `VDD_DIG2`/LPAV active load (including when A35 is awake and using LPAV/GPU/DDR), and evaluate LPAV switching noise coupling onto the RTD rail.

## References

- NXP i.MX 8ULP Datasheet (`IMX8ULPCEC-datasheet.pdf`, Rev. 1):
  - `Figure 1`: i.MX 8ULP Block Diagram.
  - `Section 4.3` / `4.3.1`: Power sequencing (system) and Power-on sequencing (pages 36 to 38).
  - `Figure 3`: Power-on sequence.

- NXP i.MX 8ULP Reference Manual (`IMX8ULPRM`):
  - LPAV power domain architecture and power switches (`PS7` to `PS13`): `[TBD: fill in exact section number]`.
  - Power Management / RTD-to-LPAV interconnect and boot/low-power modes: `[TBD: fill in exact section number]`.

- NXP PCA9460 PMIC datasheet (`PCA9460_datasheet.pdf`) and BioNode rail mapping ([power-managment.md](power-managment.md)).
