# Power Managment

## Power Rails:

**Note:**      PCA - PCA9460BUKZ              
               TPS - TPS610333DRLR              

| Name | PMIC Regulator | Power Input | Nominal Voltage | Current Rating | Circuit Domain | Note |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| VBAT | None | None | 2.85V to 4.2V | ~2A | Power / Digital | |
| VDD1V8_SYS | PCA_BUCK_1 | VBAT | 1.8V | 1A | Digital | |
| VDD1V0_M33 | PCA_BUCK_2 | VBAT | 1V | 1A | Digital | |
| VDD1V0_A35 | PCA_BUCK_3 | VBAT | 1V | 1A | Digital | |
| VDD1V1_DDRQX | PCA_BUCK_4 | VBAT | 1.1V | 1A | Digital | |
| VDD0V6_DDRQ | PCA_LDO 1 | VDD1V1_DDRQX | 0.6V | 250 mA | Digital | VDD1V1_DDRQX will power on before VDD0V6_DDRQ (approx 6ms before) |
| VDD3V0_BAT | PCA_LDO_SVNS | VBAT (Internal) | 3.0V | 10 mA | Digital | |
| VDD3V3_SYS | PCA_LDO_2 | VDD5V0_SYS | 3.3V | 250 mA | Digital | |
| VDD3V3_eMMC | PCA_LDO_3 | VDD5V0_SYS | 3.3V | 250 mA | Digital | |
| VDD5V2_SYS | TPS_BOOST | VBAT | 5.2V | ~1A | Power / Analog | TPS_BOOST needs to be enabled before PMIC_ON_REQ asserts high (PMIC Power sequencing starts), since LDO2 (T9) and LDO3 (T12) input power is VDD5V0_SYS.|


- **PCA9460BUKZ (A1 Silicon) Errata (`ES_PCA9460`, ER1):** In case of power cycle / dead battery, `VSYS` must drop below **200 mV** before power is reapplied via USB Charging, otherwise the internal `VINT` LDO can fail to initialize and stall power-up. It is a edge case, since this only a problem if the user plugs in charging almost immediately after UVLO gets triggered. A2 silicon (`PCA9460BAUKZ`) is out of stock everywhere (even JLC global sourcing), going to add a `VSYS` active discharge / bleed path. I will try to keep leakage current to minimmum while balancing low discharge time. Also need to make sure something else like a pull up is not leaking current into VSYS and holding the voltage up

### Processor (i.MX 8ULP):

| Name | Purpose | Nominal Voltage (V) | Nominal Current Consumption (mA) | Voltage Rail | Note |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `VDD18_IOREF_1` | I/O voltage reference | 1.8V | | VDD1V8_SYS | Shorted internally to `VDD18_IOREF_2` |
| `VDD18_IOREF_2` | I/O voltage reference | 1.8V | | VDD1V8_SYS | Shorted internally to `VDD18_IOREF_1` |
| `VDDQX_AO_DDR` | DDR IO supply for CKE and RESET_N pads | 1.1V | | VDD1V1_DDRQX | |
| `VDDQX_DDR` | DDR IO supply | 1.1V | | VDD1V1_DDRQX | Pre-Driver, Power gated via PCA_LSW4 |
| `VDDQ_DDR` | DDR IO supply | 0.6V | | VDD0V6_DDRQ | Output Driver |
| `VDD_ANA18` | 1.8V analog supply to ADCs, DACs | 1.8V |  | VDD1V8_SYS | Alternate reference source for ADCs, DACs |
| `VDD_ANA33` | 3.3V analog supply to ADCs, CMPs | 1.8V, 3.3V | | VDD1V8_SYS | |
| `VDD_CSI11` | MIPI CSI 1.0V supply | 1.0V | | VDD1V0_A35 | |
| `VDD_CSI18` | MIPI CSI 1.8V analog supply | 1.8V | | VDD1V8_SYS | Power gated via PCA_LSW3 |
| `VDD_DDR_PLL` | DDR PLL 1.0V supply | 0.7 ~ 1.1V | | VDD1V0_A35 | |
| `VDD_DIG0` | RTD supply | 0.7 ~ 1.15V | | VDD1V0_M33 | |
| `VDD_DIG1` | APD supply | 0.7 ~ 1.15V | | VDD1V0_A35 | |
| `VDD_DIG2` | AVD supply | 0.7 ~ 1.15V | | VDD1V0_M33 | Deviates from default rail mapping to support tiered display (M33 driving display while A35 is off) |
| `VDD_DSI11` | MIPI DSI 1.0V supply | 1.0V | | VDD1V0_M33 | Deviates from default rail mapping to support tiered display (M33 driving display while A35 is off) |
| `VDD_DSI18` | MIPI DSI 1.8V analog supply | 1.8V | | VDD1V8_SYS | Power gated via PCA_LSW3 |
| `VDD_FUSE18` | Fuses 1.8V supply | 1.8V | | VDD1V8_SYS | |
| `VDD_PLL18_0` | 1.8V supply to FRO, RTD PLL0, RTD PLL1 | 1.8V | | VDD1V8_SYS| |
| `VDD_PLL18_1` | 1.8V supply to APD PLL2, APD PLL3 | 1.8V | | VDD1V8_SYS | |
| `VDD_PLL18_2` | 1.8V supply to AVD PLL4 | 1.8V | | VDD1V8_SYS | |
| `VDD_PMC11_DIG0_CAP` | RTD driver output | 0.7 ~ 1.15V | | None (10k Pull Down) | For RT (M33) domain LDO output. Using external PMIC supply so 10k Pull Down |
| `VDD_PMC18` | 1.8V supply to ADCs, CMPs, DACs, OSC, LPOSC, PowerSys, MIPI DSI, MIPI CSI | 1.8 | | VDD1V8_SYS | Alternate reference to CMPs |
| `VDD_PMC18_DIG0` | RTD driver input | 1.8V | | None (10k Pull Down) | For RT (M33) domain LDO input. Using external PMIC supply so 10k Pull Down |
| `VDD_PTA` | Port A I/O supply | 1.8V, 3.3V | | VDD1V8_SYS | |
| `VDD_PTB` | Port B I/O supply | 1.8V | | VDD1V8_SYS | |
| `VDD_PTC` | Port C I/O supply | 1.8V, 3.3V | | VDD1V8_SYS | Power gated via PCA_LSW1 |
| `VDD_PTD` | Port D I/O supply | 1.8V, 3.3V | | VDD1V8_SYS | Power gated via PCA_LSW1 |
| `VDD_PTE` | Port E I/O supply | 1.8V, 3.3V | | VDD1V8_SYS | |
| `VDD_PTF` | Port F I/O supply | 1.8V, 3.3V | | VDD1V8_SYS | |
| `VDD_USB0_18` | USB0 1.8V supply | 1.8V | | VDD1V8_SYS | Power gated via PCA_LSW2 |
| `VDD_USB0_33` | USB0 3.3V supply | 3.3V | | VDD3V3_SYS | |
| `VDD_USB1_18` | USB1 1.8V supply | 1.8V | | VDD1V8_SYS | Power gated via PCA_LSW2 |
| `VDD_USB1_33` | USB1 3.3V supply | 3.3V | | VDD3V3_SYS | |
| `VDD_VBAT18_CAP` | VBAT driver output | 1.8V | | None (Bulk Cap) | For I/O, VBAT domain. Only Bulk Cap |
| `VDD_VBAT42` | RTC Battery supply | 2.7 ~ 4.4V | | VDD3V0_BAT | |
| `VREFH_ANA18` | ADCs reference High | 1.1 ~ 1.8V | | VDD1V8_SYS | |
| `VREFL_ANA` | ADCs reference Low | 0V | | GND | |
