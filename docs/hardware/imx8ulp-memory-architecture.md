# i.MX 8ULP Memory Architecture

**Date:** 2026-12-11

## System Architecture

![Figure 455: i.MX 8ULP bus and memory architecture](images/imx8ulp-memory-architecture/imx8ulp-bus-architecture.png)

## Memory Hierarchy

![Figure 453: i.MX 8ULP memory hierarchical architecture](images/imx8ulp-memory-architecture/imx8ulp-memory-hierarchy.png)

8ULP memory hierarchy principles:

- Memory blocks are categorized into 3 levels based on access latency from the respective bus master to the memory destination:
  - Level 1 memory: Zero wait-state access latency.
  - Level 2 memory: 1 or more wait-state access latency.
  - Level 3 memory: External memory device.
  - A memory block can be Level 1 memory for one bus master while being Level 2 memory for another bus master (for example, Shared SRAM is Level 1 memory for Cortex-M33, while it is Level 2 memory for the GPUs).

- All memories are accessible by all bus masters with the following exceptions:
  - Cache memories, which are only accessible by the respective core(s).
  - HiFi ITCM and DTCM, which are dedicated to the HiFi DSP.
  - Boot ROMs, which are accessible by the respective cores and some designated bus masters.

- Memory access control is managed via configurations of XRDC on the AP side and TRDC on the RT side.

## Shared SRAM:

- Accessible Size by Initiator:

![Initiators and accessible size in KB](images/imx8ulp-memory-architecture/rtd-shared-sram-accessible-size.png)

- Display block:

**Important:** Display block can access the shared SRAM via -> NIC_LPAV -> Shared SRAM (connected to S6), so upto 768KB SRAM can be used as framebuffer memory which helps run the display witch APD and DDR powered down but display size and resolution that can be driven using internal SRAM is limited. (See )

## Notes
