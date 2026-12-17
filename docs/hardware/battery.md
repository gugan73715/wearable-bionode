# BioNode V1 Battery Subsystem

| Field | Value |
|---|---|
| Document | BioNode V1 Battery Subsystem |
| Version | v0.1 |
| Applies to | V1, board Rev A and later |
| Status | Draft |
| Date | 2026-12-17 |
| Author | Gugan |

## 1. Purpose and scope

This document captures the research state, constraints, evaluated cell options, FPC tail pinout considerations, and open decisions for the BioNode V1 battery subsystem.

- Applies to BioNode V1, pairing a 1S LiPo cell with the ADI `MAX17335` fuel-gauge/charger front end and the NXP `PCA9460` PMIC.

- Because the compute-to-sensor board interconnect is moving to an FPC (rather than a mezzanine connector), an FPC-tail battery is also under evaluation alongside off-the-shelf wire-lead cells.

- Cross-references `OD-04` (power tree finalization), `R-05` (sourcing), `R-12` (unprotected LiPo safety), and `R-13` (mechanical/Z-height stack fit) in [scope.md](../scope.md).

## 2. Requirements

- Target capacity is 500 to 750 mAh from a single-cell (1S) LiPo pouch with an FPC cable.

- Target size is max 36 mm x 36 mm x 6 mm.

- With or without PCM is fine.

- Sourceable at low MOQ and under 50 CAD.

- Must have an internal NTC.

- Preferably has a datasheet with battery specs, FPC connector specs, and pinout.

## 3. Current state

- Rough power-budget estimates (to be revalidated): ~18 to 24 h mixed active use and ~2.5 to 3 day base floor with radios off.

- Prior always-on tier estimates (to be revalidated): dominated by the internal SSRAM framebuffer, Cortex-M33, and DDR self-refresh; display power is ~165 mW at 100% brightness and ~22 mA at the cell at 50% brightness.

- The `MAX17335` front end includes a dedicated thermistor (NTC) input, so the battery's NTC line can and should be wired in for thermal protection and safe charging.

- Runtime is governed far more by display and SoC efficiency than by cell energy density. Cell selection should optimize for mechanical fit, real documentation, and safe charging rather than chasing marginal chemistry density gains.

## 4. Constraints

- Watch form factor leaves a tight footprint and limited Z-height. Cell thickness (6 mm max target) must be verified against the full enclosure stack (compute board, sensor board, display, and cell under case height); Z-height remains an open mechanical constraint (TODO: confirm).

- 1S configuration only. Both the `MAX17335` charge path and fuel-gauge configuration must match the chosen cell's exact maximum charge voltage.

## 5. Open problems and decisions

1. FPC tail vs. wire leads: an FPC tail is preferred for a clean watch assembly, but single-unit retail availability, an FPC tail, and a real datasheet rarely coexist. Most FPC-tail cells are OEM or custom orders.

2. Charge voltage: high-voltage (HV) watch cells (4.35 to 4.47 V full charge) store more energy than standard 4.2 V cells, but charger and gauge settings must match the cell's exact spec. A mismatch either strands capacity or overcharges the cell, which is the primary reason to require a cell with a datasheet stating the exact charge voltage.

3. FPC pinout: no branded smartwatch publishes its battery FPC pinout, and service manuals only cover mechanics. Expect 3 to 4 contacts (`B+`, `B-`, `NTC` typically 10 kOhm at 25 C with B=3435, and an optional `ID` or single-wire `SWI`/`HDQ` line used by Apple). Design the front end for `NTC`, prefer a plain `B+`/`NTC`/`B-` cell, and avoid cells expecting host authentication over an ID/1-wire line.

4. Protection (PCM): decide whether the cell ships with an integrated PCM on its tail or as bare tabs feeding the `MAX17335` protection FETs, avoiding unintended double protection.

5. Sourcing and provenance: aftermarket replacement cells have unknown QC and no datasheet, while documented and certified cells carry a price premium. Decide the split between prototype sourcing and final build sourcing.

6. Capacity target: confirm the 500 to 750 mAh target against the revalidated runtime budget.

## 6. Battery options evaluated

| Option | Capacity | Voltage (nominal / max charge) | Dimensions | Termination | Datasheet | PCM | Availability / MOQ | Notes |
|---|---|---|---|---|---|---|---|---|
| Samsung Galaxy Watch 5 Pro replacement cell (`EB-BR925ABY` / `GH43-05116A`, aftermarket) | ~570 mAh (590 mAh typical) | 3.88 V / ~4.47 V (HV, TODO: confirm) | ~27.8 x 25.0 x 6.8 mm | FPC tail (Samsung pinout) | None | Unverified (TODO: confirm) | Single unit (~20 to 30 CAD, aftermarket) | Genuine FPC-tail watch cell available singly, but HV voltage and pinout must be confirmed/reverse-engineered, 6.8 mm thick, unknown QC. Good mechanical/FPC reference, not suitable for a safety case. |
| Grepow round / shaped wearable cells (e.g. `GRP6035033`, `GRP6530027`, `GRP704230`, `GRP363027`, `GRP473027`) | 225 to 835 mAh across examples (`GRP6035033` ~630 mAh round, `GRP6530027` 430 mAh, `GRP704230` 835 mAh, `GRP363027` 225 mAh, `GRP473027` 330 mAh) | HV (3.8 V / 4.35 V, e.g. `GRP6530027`, `GRP363027`, `GRP473027`) and standard (3.7 V / 4.2 V, e.g. `GRP704230`) (TODO: confirm exact spec per part) | Round and shaped; varies by part (TODO: confirm per datasheet) | Bare tabs on DigiKey-stocked parts; FPC tail by custom quote | Yes (per part) | Bare tabs on stocked parts (TODO: confirm per part) | DigiKey-stocked for tab cells; custom quote for FPC tail | Dedicated wearable-cell maker; closest to watch form factor with real documentation. |
| Jauch Quartz (e.g. `LP503040JH`) | 600 mAh (`LP503040JH`) | 3.7 V / 4.2 V (all cells) | 42.0 x 30.5 x 5.4 mm (`LP503040JH`) | Wire leads | Yes + UN38.3, UL1642, IEC62133-2 certs | Yes | DigiKey, single unit | Best documentation and safety paperwork; rectangular wire-lead format. |
| EEMB `LP562438` | 500 mAh | 3.7 V / 4.2 V | 40 x 24.5 x 5.9 mm | Wire leads | Yes | Yes | Widely stocked | Matches 500 mAh target with datasheet; rectangular wire-lead format. |
| TinyCircuits `ASR00035`; PKCELL / LiPol `503035` | 500 mAh | 3.7 V / 4.2 V (TODO: confirm max charge per datasheet) | Varies by part (TODO: confirm per datasheet) | JST (`ASR00035`); wire leads (`503035`) | Yes | Yes on `503035` (TODO: confirm on `ASR00035`) | Single unit, hobby-friendly retail | Fully documented, easy to source for bench bring-up. |
| Alibaba low-MOQ FPC-tail cells (e.g. Shenzhen Data Power `582830` 600 mAh FPC; Looyee / SOSLLI smartwatch cells) | ~600 mAh (`582830` example; varies by part) | Standard or HV depending on cell (TODO: confirm per datasheet) | Varies by part (TODO: confirm per drawing) | FPC tail | On request (unverified until received) | Varies (TODO: confirm whether on tail) | Low MOQ (e.g. MOQ ~2 for Data Power `582830`) | Practical low-MOQ route to a real FPC-tail cell; QC varies by supplier. |

### Option notes

- Aftermarket branded cells (`EB-BR925ABY` / `GH43-05116A`) lack datasheets and provenance, so they should not be used to establish charging or safety margins, though buying one is a cheap way to inspect real watch FPC construction and connector sizing.

- Stocked Jauch, EEMB, Grepow, TinyCircuits, and PKCELL/LiPol cells provide verifiable charge-voltage and discharge limits for safe `MAX17335` bring-up.

- Getting an FPC tail with real documentation requires either a custom quote (such as Grepow) or vetting a low-MOQ Alibaba supplier and verifying the datasheet and sample before trusting it.

## 7. FPC tail and pinout notes

- Typical smartwatch/phone battery FPC line set has 3 to 4 contacts: `B+` (`Pack+`), `B-` (`Pack-`/`GND`), `NTC`/`TH` (typically 10 kOhm at 25 C, B=3435), and an optional `ID` or single-wire (`SWI`/`HDQ`) line.

- Reference documented 3-pin wire example: Jauch `LP523450JU` datasheet lists Pin 1 red positive (`B+`), Pin 2 yellow `NTC`, and Pin 3 black negative (`B-`).

- Reverse-engineering method for an undocumented FPC tail: measure ~3.8 V across two pads with a multimeter to identify `B+` and `B-`, measure ~10 kOhm from a third pad to `B-` to identify `NTC`, and treat a fourth pad (if present) as `ID`/1-wire.

- `MAX17335` design implication: route the cell's `NTC` line to the `MAX17335` thermistor input (expecting 10 kOhm, B=3435; verify thermistor curve/beta against the chosen cell datasheet), and avoid cells that require host authentication over an `ID`/1-wire line.

## 8. Competitive benchmarking (context only)

| Watch | Capacity | Notes |
|---|---|---|
| Samsung Galaxy Watch Ultra 2 | ~800 mAh (rated 784 mAh) | HV LiPo pouch |
| Garmin Fenix 8 (51 mm AMOLED) | ~779 mAh | HV LiPo pouch |
| Apple Watch Ultra 3 | Undisclosed officially | Teardown estimate ~mid-500s mAh (unverified, not an official figure) |
| Google Pixel Watch 4 | 455 mAh (45 mm) / 325 mAh (41 mm) | HV LiPo pouch |

- All four platforms use HV LiPo pouch cells in roughly the 450 to 550 Wh/L volumetric band from similar supply chains, so no vendor holds a decisive cell-chemistry advantage.

- Garmin's multi-day runtime comes from system efficiency (MIP display option and low-power coprocessor architecture), not a denser battery. This reinforces that BioNode's runtime is an efficiency problem (tiered display and low-power sensing), not a cell-density problem.

## 9. Current direction / leaning

- Use a two-path approach: bring up and validate the `MAX17335` charging, protection, and fuel-gauge path first with a documented off-the-shelf wire-lead or tab cell (Jauch, EEMB, or a DigiKey-stocked Grepow part), then move to a custom or low-MOQ FPC-tail cell (Grepow quote or vetted low-MOQ FPC supplier) for final mechanical integration.

- Use the aftermarket Samsung Galaxy Watch 5 Pro cell (`EB-BR925ABY` / `GH43-05116A`) only as an inexpensive mechanical and FPC reference, not as the production or safety-baseline cell.

- Always configure the `MAX17335` charger and fuel-gauge parameters to match the selected cell's documented maximum charge voltage.

## 10. Next steps and things to confirm

- [ ] Revalidate the BioNode V1 runtime power budget (always-on SSRAM/M33/DDR self-refresh and display draw) and confirm the 500 to 750 mAh capacity target.

- [ ] Confirm the Z-height stack budget (compute board, sensor board, display, enclosure walls, and candidate cell thickness).

- [ ] Select and order a documented prototype cell (Jauch, EEMB, or DigiKey-stocked Grepow) for `MAX17335` bench bring-up.

- [ ] For any candidate FPC-tail cell, obtain or measure the exact pinout, confirm the NTC resistance/beta spec (10 kOhm, B=3435), verify the maximum charge voltage, and confirm whether a PCM is present on the tail to avoid double protection with `MAX17335`.

- [ ] Add a dedicated battery-selection Open Decision in [scope.md](../scope.md) (or split/expand `OD-04`, which currently bundles battery capacity and physical fit inside general power-tree finalization without tracking termination, charge voltage, PCM ownership, or prototype vs. final sourcing).

## 11. References

- BioNode V1 Scope (`OD-04`, `R-05`, `R-12`, `R-13`): [scope.md](../scope.md)

- BioNode Power Rail Mapping (`PCA9460BUKZ`, `MAX17335`): [power-managment.md](power-managment.md)

- BioNode Versioning and Naming Convention: [versioning-and-naming-convention.md](../versioning-and-naming-convention.md)

- BioNode High-Level Diagram: [Wearable BioNode.drawio](Wearable%20BioNode.drawio)

- Documented 3-pin NTC wire reference: Jauch `LP523450JU` datasheet.

## Revision history

| Version | Date | Author | Change | Reason |
|---|---|---|---|---|
| v0.1 | 2026-12-17 | Gugan | Initial draft | Capture V1 battery requirements, constraints, evaluated cells, FPC pinout notes, and open decisions |
