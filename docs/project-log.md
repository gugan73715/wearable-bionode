# BioNode Project Log

## Date 13/11/2026 (Revamp Day)

- **MAJOR ARCHITECTURAL CHANGE:** 

The major architectural change this revamp is the jump from an MCU-class device to an application-processor-class one, targeting the tier of Apple, Samsung, and Google smartwatches rather than a simple MCU wearable. The earlier design was a single real-time MCU running everything with no OS. The revamp moves to a heterogeneous processor: an applications core running open-source Linux, plus a real-time core running an RTOS as t3he always-on sensing core, the same split those commercial smartwatches use (a rich AP alongside an always-on low-power domain).

The applications domain adds a full Linux environment: substantially more compute, a real operating system with a filesystem, process model, and driver framework, high-speed external DDR memory, and managed storage, a different class of platform than a bare-metal MCU.

The cost is a large step up in complexity. On hardware, it brings in high-speed external DDR memory, a high-speed display interface, managed storage, and a multi-rail power architecture feeding the applications processor, all on a compact mixed-signal board alongside sensitive analog and multi-band RF. On software, it adds the entire embedded-Linux stack (bootloader, kernel, devicetree, BSP, graphics) on top of the RTOS firmware, a major new effort. It also opens a different class of problems to solve: memory sourcing and cost, open-source driver support for the GPU and the display, and how the real-time and Linux domains share the display across power states.

- Started research on similar market options, specifically Apple / Samsung / Garmin watches. Focusing on high level like OS, processor, display, power managment etc..

- Looked into memory on popular options, DDR DRAM seems standard but often integrated as a SiP (Apple), not a option for me and even a SoM will be too big. Going with external DDR DRAM, for storage considering a eMMC.

- Sticking with BLE, GNSS and S-band LoRA for now. No LTE, mainly cause of extra complexity and power budget. Probably going to use users's phone to access any LTE based features via BLE, similar to some apple watch models. Will consider LTE for V2.

- As for circuit domain assignment between boards, still some problems to be figured out here. Reading up on stuff like circuit domain coexistance, RF desense etc..

- Never forget most things in real world is non linear. RF on analog sensor board can still cause problems due to rectification turning RF into a DC offset. Reading up a bit on Analog CMOS, small and large sig analysis.

- Looked through NXP's AP SoCs, some good options like imx8ulp.

## Date 16/11/2026

- looking into open source linux based OS for wearables. Need a rough idea of the OS to get processor requirements.

- There are some OS options but nothing concrete and they all restrict SoC options.

- Gonna do touch screen GUI, possibly GPU rendered.

- ML something for V2 maybe. But speccing memory and compute keeping that in mind.

- Sourcing SoC is very diffcult. Most have no stock in LCSC. Will likely have to use global sourcing.

- Likely going with imx7/8ulp, trying find a version that has stock and decent price.

- Considering a vendor BSP with very little modification for V1, NXP has good support for linux.

- Looked into a rough idea of what software architecture will look like, just to know what i am getting myself into and scope of things. Good news is there is a lot of documentation on running linux on NXP SoC'c, alot of step by step guides as well. Bad news is it is still quite a bit complicated for me without any software background. Will likely need to spend some time on software basics.

- For RAM, LPDDR4x seems to be best option for wearables mainly cause of low power and lower voltage helps lower power consumption. Geenrally supported by NXP SoC's as well. Apple seems to using from 1-4GB based on model. Targetting 1-2GB.

- Looked through LCSC for RAM options, shortlisted two - W66DP2RQ (Winbond, 1GB LPDDR4/4x SDRAM) and K4F8E3S4HD (Samsung, 1GB LPDDR4 SDRAM). Package seems to standard at 200FBGA (about 10x15mm), it is big but no other option. Crazy expensive and almost no stock. Nuts.

- Spending some time on RAM datasheet, just to get a idea.

- Re-Init the repo with more detailed folder structure for proper documentation.

## Date 20/11/2026

- Decided on MIMX8UD5DVK08SC NXP imx8ulp SoC - 