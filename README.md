# Wearable BioNode
BioNode is a 30×30 mm biosignal smartwatch on an NXP i.MX heterogeneous-core SoC (Cortex-A running Linux with a touchscreen GUI, Cortex-M for always-on sensing). Features a 24-bit ECG/EMG, SpO₂/HR, EDA, temp, and motion with a emergency beacon feature: GNSS location over BLE to a phone, with LoRa and satellite fallback. Dual-PCB HDI stack.

## Planning and Scope

- [Project Scope (V1 vs V2)](docs/scope.md): Defines what is in V1 bring-up, what is deferred to V2, what is out of scope, and open decisions.

- [Versioning and Naming Convention](docs/versioning-and-naming-convention.md): Defines independent version axes for product generations, PCB revisions, controlled docs, and firmware/software images.

## Hardware Design Decisions

- [Tiered Display Power Architecture (i.MX 8ULP)](docs/hardware/tiered-display-power.md): Documents re-homing `VDD_DIG2`/`VDD_DSI11` to the M33/RTD 1.0 V buck for an always-on display tier without waking Linux/A35.

