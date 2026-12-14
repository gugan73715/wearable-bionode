# Display

**Date:** 2026-12-11

## Requirements

- Size less than 40 mm x 40 mm

- MIPI-DSI interface

- AMOLED for quality and low power

- Integrated touch sensor

- Integrated display driver

- Low MOQ sourceable

- Made for wearables

- Cost < 70 CAD

- **Nice to have:** i.MX 8ULP Linux driver support for touch and display driver IC

## Candidates

### Preliminary candidate: `DMGXO0178X3CA` (DisplayModule)

![DMGXO0178X3CA 1.78-inch AMOLED module](images/display/dmgxo0178x3ca.png)

Specs verified from `docs/hardware/external/docs-critical/DMGXO0178X3CA_Datasheet.pdf` (V1.0.0):

| Parameter | Specification |
| :--- | :--- |
| Screen size / type | 1.78" LTPS-AMOLED active matrix |
| Resolution / color | 368 (RGB) x 448, 16.7M colors (Real RGB), 0.026(H) x 0.078(V) mm pitch |
| Optical | 350 nits typ (315 min, 385 max), 100,000:1 contrast typ, 80°+ viewing angle, 2 ms typ response |
| Outline / active area | 30.6 (W) x 37.99 (H) x 0.804 (T) mm outline; 28.70 (W) x 34.94 (H) mm active area |
| Touch | On-cell capacitive touch without cover lens (`CHSC5816`, I2C + `TP_INT` + `TP_RESET`) |
| Display driver IC | `ICNA3311` (same as `CO5300`) |
| Interfaces | 1-lane MIPI-DSI (`MIPI_CLKP/N`, `MIPI_D0P/N`, `LCD_RESET`, `LCD_TE`) and SPI |
| Mating connector | 34-pin, Panasonic `AXG7300J4HB1` or equivalent |
| Power rails | `VBAT`: 2.9 to 4.8 V (3.7 V typ); `IOVCC`: 1.65 to 1.95 V (1.8 V typ); `TP_VDD`: 2.8 to 3.3 V (3.0 V typ, pin table notes 3.3 V); `VCI_EN` enable |
| Power consumption | 165 mW typ, 175 mW max (100% pixels on, 350 nits, `VBAT` = 3.7 V, `IOVCC` = 1.8 V) |
| Power-on sequence | `VDDI` on -> `VCI` on (`Ton1` > 0 us) -> `RESX` high (`T2` >= 10 ms) -> first MIPI command (`T3` >= 10 ms) -> `SLPOUT` -> `DISP ON` (`T4` >= 60 ms) |

- **Fit against requirements:** Meets size (30.6 x 37.99 mm < 40 x 40 mm), 1-lane MIPI-DSI, AMOLED, integrated on-cell touch, integrated display driver, wearable form factor, and low MOQ availability from DisplayModule.

- **Driver status:** `ICNA3311` (`CO5300`) has Zephyr driver support (good fit for the M33/RTD domain), but lacks official NXP Linux DRM and `CHSC5816` touch drivers for i.MX 8ULP (would require custom Linux driver work).

*(Additional candidates with official NXP i.MX 8ULP Linux DRM/touch support TBD.)*

## Selection

- **Current choice:** `DMGXO0178X3CA` (preliminary). It meets every hard requirement; the only open item is driver support, not hardware fit.

- **Open decision:** Commit to custom Linux DRM plus `CHSC5816` touch-driver work for `ICNA3311`, or keep searching for an ~1.8" AMOLED MIPI-DSI touchscreen with official NXP i.MX 8ULP Linux DRM and touch support.

## Architecture

### Display ownership (tiered)

- Drive the rich Linux touchscreen GUI from the Cortex-A35 (APD) when awake, and an always-on / low-power UI from the Cortex-M33 (RTD) with the APD and LPDDR4X powered down.

- Full rationale and power states: see [tiered-display-power.md](tiered-display-power.md) and [imx8ulp-memory-architecture.md](imx8ulp-memory-architecture.md).

### Framebuffer in shared SRAM

- The display block can reach the RTD shared SRAM via `NIC_LPAV -> Shared SRAM (connected to S6)`, so up to **768 KB** of internal SRAM is usable as framebuffer memory. This lets the display run with the APD and DDR powered down, though it caps the resolution/size drivable from internal SRAM.

- Budget for `DMGXO0178X3CA` - 368x448 display (single framebuffer, 24-bit RGB888):
  - Pixels: `368 * 448 = 164,864`
  - Bytes: `164,864 * 3 = 494,592` (`494.6 KB` decimal / `483.0 KiB` binary)
  - Headroom for RTD / other LPAV blocks: `768 - 494.6 = 273.4 KB` (`285.0 KiB` binary)

## Scope (V1 / V2)

- **V1:** Prove 1-lane MIPI-DSI bring-up and tiered display ownership on the dev build.

- **V2:** Cover glass, optical bonding, and enclosure-integrated touch tuning. See [scope.md](../scope.md).

## Open questions / To verify

- [ ] Confirm RTD control over `VCI_EN`, `LCD_RESET`, `TP_RESET`, `TP_INT`, and the display rails (`VBAT`, `IOVCC`, `TP_VDD`, `VDD_DSI18`) so the M33 can sequence and drive the panel independently.

- [ ] Validate M33-only MIPI-DSI bring-up using internal shared SRAM on an i.MX 8ULP EVK with the APD and DDR powered down.
