# Biosensing Electrodes

**Date:** 2026-12-16

This document covers commercial smartwatch electrode reference research, dry-electrode material tradeoffs for BioNode's sensing modalities (ECG, EMG, bipolar EDA, and RLD), and the V1 dev-board validation plan (`OD-06`, `R-10` in [scope.md](../scope.md)).

## 1. Commercial Smartwatch Reference Research

| Watch | Electrical Modalities | Front / Side Electrode (Opposite Hand) | Back / Wrist Electrode | Materials and Coatings |
| :--- | :--- | :--- | :--- | :--- |
| Apple Watch (Series 4+, Ultra) | Single-lead ECG | Digital Crown | Conductive rings/pads on sapphire and ceramic back crystal | Titanium (or stainless steel depending on case tier) on the Digital Crown; PVD thin-film chromium silicon carbon nitride (`CrSiCN`, and `AlTiN` in Apple patent US20200229761) on the back crystal for wear and sweat resistance. |
| Google Pixel Watch (2 / 3 / 4) and Fitbit Sense | Single-lead ECG, cEDA (continuous EDA on Pixel Watch 2+; on-demand EDA on Fitbit Sense) | Haptic crown (Pixel Watch); vapor-deposited stainless steel display frame (Fitbit Sense) | Wrist-facing metal contact electrodes around rear optical sensor array | Medical-grade stainless steel contact points and vapor-deposited metal layers bonded into the rear housing/glass boundary (Google safety disclosures note trace nickel below EU REACH release limits). |
| Garmin (Venu 2 Plus, Venu 3, fēnix 7 Pro / 8, epix Pro) | Single-lead ECG | Metal outer watch bezel wired internally to the ECG front end | Metal ring surrounding the rear optical sensor, separated from the caseback by an insulating ring | Stainless steel (standard editions) or titanium (premium editions), with optional PVD or DLC (Diamond-Like Carbon) conductive surface finishes on dark variants. |
| Samsung Galaxy Watch (Watch 4+ / Classic / Ultra, BioActive Sensor) | Single-lead ECG, 4-electrode BIA (body composition) | Two physical metallic side buttons | Two conductive electrode surfaces integrated into the curved rear glass / sensor housing | Stainless steel (Classic) or titanium (Pro / Ultra) with PVD/DLC finishes on dark models; conductive electrode surfaces embedded into the rear glass/composite backplate. |

### Key takeaways from commercial watches

- None of the major commercial smartwatches use bare `Ag/AgCl` on the watch body because `Ag/AgCl` wears mechanically, scratches, and tarnishes under long-term sweat exposure.

- Commercial watches favor hard, corrosion-resistant, biocompatible metals or conductive ceramic PVD coatings (`CrSiCN`, `TiN`, stainless steel, titanium) and handle higher dry-contact impedance and polarization in the analog front end and DSP.

- Google Pixel Watch (cEDA) and Samsung (BIA) both run wrist-facing electrical impedance/conductance measurements through stainless steel or conductive rear-glass electrodes rather than `Ag/AgCl`, relying on AC / bipolar excitation instead of pure DC to avoid electrode polarization drift.

- Thin-film PVD on sapphire (`CrSiCN`) and custom-molded conductive rear glass require high-volume tooling and are not realistic for BioNode V1 low-MOQ builds.

## 2. Dry Electrode Material Tradeoffs

BioNode uses dry skin-contact electrodes across three different frequency regimes: ECG (~0.05 to 100 Hz, sensitive to low-frequency baseline wander), EMG (~10 to 500 Hz, less sensitive to DC polarization but sensitive to mechanical contact stability), and bipolar EDA (< 5 Hz skin conductance, where DC polarization corrupts readings unless AC/bipolar excitation is used).

| Material | Contact Impedance | Polarization Behavior | Durability and Biocompatibility | Fit for BioNode V1 |
| :--- | :--- | :--- | :--- | :--- |
| `Ag/AgCl` (sintered pellet or Ag-plated forming AgCl with sweat) | Lowest among dry options | Non-polarizable (reversible `Ag + Cl- <-> AgCl + e-`) | Wears down mechanically and discolors/corrodes with prolonged sweat | Best electrical benchmark for dev-board comparison (ECG and EDA); harder to keep durable for everyday wear unless replaceable. |
| 316L Stainless Steel | Moderate (drops with steady skin pressure) | Polarizable (passive chromium oxide layer) | Very durable, cheap, easy to CNC or buy off-the-shelf; trace nickel can irritate sensitive skin | Strong V1 candidate for wrist contacts; works well with AC/bipolar EDA on `AD5940` and standard high-input-impedance ECG/EMG AFEs. |
| Raw Titanium (Grade 2 / 5) | Moderate to high (insulating native `TiO2` oxide) | Polarizable / capacitive | Hypoallergenic (nickel-free), lightweight, corrosion-proof | Good mechanical and skin-safety choice, though native oxide raises low-frequency impedance compared to `TiN` or `316L`. |
| Titanium Nitride (`TiN`) coated Ti or steel | Low to moderate (better than raw Ti) | Semi-polarizable / pseudo-capacitive | Extremely hard, scratch-resistant, biocompatible (implant-grade) | Strong commercial-style candidate if low-MOQ PVD coating is accessible; likely easier to target for V2 unless small-batch coated parts are available. |
| Gold (`Au`) plating (hard gold over brass/Cu/steel) | Moderate to high at low frequencies | Highly polarizable (capacitive double layer) | Biocompatible and corrosion-resistant; thin ENIG plating wears through under chronic wrist friction | Very convenient for the on-demand side ECG contact (off-the-shelf gold-plated target pads/connectors) and quick V1 dev tests; less ideal as thin PCB plating for chronic wrist wear. |

## 3. BioNode Electrode Requirements and Current Architecture

Per [Wearable BioNode.drawio](Wearable%20BioNode.drawio) and [scope.md](../scope.md), V1 requires five skin-contact electrodes:

- One side-mounted finger contact for on-demand Lead-I ECG (opposite hand touches the side contact while the wrist closes the circuit; HLD placeholder is a gold-plated target connector).

- Four bottom wrist-facing contacts on the Sensor PCB side: one ECG wrist contact, two shared EMG/EDA electrodes (switched via TI `MUX509` between `ADS1292` CH2 and `AD5940BCBZ-RL7`), and one RLD (Right Leg Drive) electrode (HLD placeholder is silver-plated titanium, unconfirmed).

- Because `AD5940BCBZ-RL7` supports bipolar AC excitation for EDA, BioNode is not strictly forced onto `Ag/AgCl` for EDA, opening up durable polarizable metals (`316L` stainless steel, titanium, gold) if dev-board testing confirms clean conductance tracking.

- V1 only needs general ESD protection on electrode inputs (staged defibrillation protection is deferred to V2).

- V1 electrodes only need to be low-MOQ sourceable, mechanically mountable to the unsealed dev build, and electrically clean enough to validate `DoD-04`; final consumer cosmetic and ingress-sealed electrode mechanics move to V2.

## 4. V1 Candidate Options to Evaluate (`OD-06`)

- Off-the-shelf gold-plated brass/copper target pads or flat spring-contact targets (especially attractive for the side ECG touchpoint and fast V1 prototyping).

- Machined or off-the-shelf `316L` stainless steel disks/inserts or flat-head low-profile contact studs for the four wrist-facing electrodes.

- Silver-plated titanium or machined titanium contacts (with or without `TiN` coating, depending on low-MOQ vendor availability and cost).

- Replaceable dry `Ag/AgCl` sintered disk inserts strictly as a golden reference during dev-board testing (and optional fallback if metal electrodes show unacceptable drift on EDA or ECG).

## 5. Dev-Board Validation Plan (Before Ordering Sensor PCB)

Per `OD-06` and `R-10`, candidate electrode materials and contact geometries will be tested on AFE dev/eval boards before locking footprints and ordering the Sensor PCB:

- [ ] Compare candidate materials (`316L` stainless steel, raw Ti, gold-plated target pad, silver-plated Ti if sourced, and an `Ag/AgCl` reference) on an `ADS1292` eval setup for dry ECG/EMG contact impedance, 60 Hz pickup, baseline wander, and motion artifact.

- [ ] Test the same dry candidates on an `AD5940` eval setup using bipolar AC excitation to verify skin-conductance tracking, polarization drift, and repeatable EDA response without gel.

- [ ] Evaluate contact surface area, slight proud protrusion above the caseback, and spacing between the four bottom wrist electrodes inside the `30 × 30 mm` footprint (ensuring reliable wrist contact without shorting via sweat).

- [ ] Confirm electrical attachment method from the electrode to the Sensor PCB (spring-loaded pogo pin against a rear contact insert, press-fit/threaded stud, or direct solderable target pad) so mechanical stress does not crack PCB joints.

- [ ] Lock V1 material, dimensions, and low-MOQ supplier before Sensor PCB layout freeze (`OD-06`).

## 6. References

- BioNode scope, risk `R-10`, and open decision `OD-06`: [scope.md](../scope.md)

- BioNode High-Level Diagram (electrode allocation and `MUX509` switching): [Wearable BioNode.drawio](Wearable%20BioNode.drawio)

- Earlier electrochemical electrode notes: [CF_Screening_Electrodes_Summary.drawio](miscelleneous/CF_Screening_Electrodes_Summary.drawio)

- Apple Watch ECG electrode coating patent reference: US Patent Application `20200229761` (*Wearable Electronic Device with Electrodes for Sensing Biological Parameters*, `CrSiCN` / `AlTiN` PVD layers on sapphire).

- Commercial reference teardowns and product disclosures: Apple Watch (Series 4+ / Ultra), Google Pixel Watch 2/3/4 and Fitbit Sense (cEDA/ECG), Garmin Venu 2 Plus / Venu 3 / fēnix 8 (ECG bezel and isolated rear ring), Samsung Galaxy Watch 4+ / Ultra (BioActive ECG and BIA).
