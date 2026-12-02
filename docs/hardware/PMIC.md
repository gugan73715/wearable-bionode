# Power Managment

## Power Rails:

| Name | PMIC Regulator | Nominal Voltage | Current Rating | Circuit Domain | Note |
| :--- | :---: | :---: | :---: | :--- | :--- |
| VDD1V8_CORE | PCA_BUCK_1 | 1.8V | 1A | Digital | |
| VDD1V0_CORE | PCA_BUCK_2 | 1V | 1A | Digital | |
| VDD1V1_DDRQX | PCA_BUCK_3 | 1.1V | 1A | Digital | |
| VDD0V6_DDRQ | PCA_LDO 2 | 0.6V | 250 mA | Digital | |
| VDD3V0_BAT | PCA_LDO_SVNS | 3.0V | 10 mA | Digital | |
| VDD3V3_CORE | PCA_LDO_3 | 3.3V | 200 mA | Digital | |
| VDD3V3_SYS | PCA_LDO_4 | 3.3V | 200 mA | Digital | |
| VDD5V0_SYS | PCA_BUCK_4 | 5V | 1A | Power | |


### Processor (imx8ulp):

| Name | Purpose | Nominal Voltage Used (V) | Nominal Load Current (mA) | Voltage Rail | Note |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `VDD18_IOREF_1` | I/O voltage reference | 1.8V | |  | Shorted internally to `VDD18_IOREF_2` |
| `VDD18_IOREF_2` | I/O voltage reference | 1.8V | | | Shorted internally to `VDD18_IOREF_1` |
| `VDDQX_AO_DDR` | DDR IO supply for CKE and RESET_N pads | 1.2V | | | |
| `VDDQX_DDR` | DDR IO supply | 1.2V | | | Pre-Driver |
| `VDDQ_DDR` | DDR IO supply | 0.6 | | | Output Driver |
| `VDD_ANA18` | 1.8V analog supply to ADCs, DACs | 1.8 | | | Alternate reference source for ADCs, DACs |
| `VDD_ANA33` | 3.3V analog supply to ADCs, CMPs | 1.8, 3.3 | | | |
| `VDD_CSI11` | MIPI CSI 1.0V supply | 1.0 | | | |
| `VDD_CSI18` | MIPI CSI 1.8V analog supply | 1.8 | | | |
| `VDD_DDR_PLL` | DDR PLL 1.0V supply | 0.7 ~ 1.1 | | | |
| `VDD_DIG0` | RTD supply | 0.7 ~ 1.15 | | | |
| `VDD_DIG1` | APD supply | 0.7 ~ 1.15 | | | |
| `VDD_DIG2` | AVD supply | 0.7 ~ 1.15 | | | |
| `VDD_DSI11` | MIPI DSI 1.0V supply | 1.0 | | | |
| `VDD_DSI18` | MIPI DSI 1.8V analog supply | 1.8 | | | |
| `VDD_FUSE18` | Fuses 1.8V supply | 1.8 | | | |
| `VDD_PLL18_0` | 1.8V supply to FRO, RTD PLL0, RTD PLL1 | 1.8 | | | |
| `VDD_PLL18_1` | 1.8V supply to APD PLL2, APD PLL3 | 1.8 | | | |
| `VDD_PLL18_2` | 1.8V supply to AVD PLL4 | 1.8 | | | |
| `VDD_PMC11_DIG0_CAP` | RTD driver output | 0.7 ~ 1.15 | | | |
| `VDD_PMC18` | 1.8V supply to ADCs, CMPs, DACs, OSC, LPOSC, PowerSys, MIPI DSI, MIPI CSI | 1.8 | | | Alternate reference to CMPs |
| `VDD_PMC18_DIG0` | RTD driver input | 1.8 | | | |
| `VDD_PTA` | Port A I/O supply | 1.8, 3.3 | | | |
| `VDD_PTB` | Port B I/O supply | 1.8 | | | |
| `VDD_PTC` | Port C I/O supply | 1.8, 3.3 | | | |
| `VDD_PTD` | Port D I/O supply | 1.8, 3.3 | | | |
| `VDD_PTE` | Port E I/O supply | 1.8, 3.3 | | | |
| `VDD_PTF` | Port F I/O supply | 1.8, 3.3 | | | |
| `VDD_USB0_18` | USB0 1.8V supply | 1.8 | | | |
| `VDD_USB0_33` | USB0 3.3V supply | 3.3 | | | |
| `VDD_USB1_18` | USB1 1.8V supply | 1.8 | | | |
| `VDD_USB1_33` | USB1 3.3V supply | 3.3 | | | |
| `VDD_VBAT18_CAP` | VBAT driver output | 1.8 | | | I/O, VBAT domain |
| `VDD_VBAT42` | Battery supply | 2.7 ~ 4.4 | | | |
| `VREFH_ANA18` | ADCs reference High | 1.1 ~ 1.8 | | | |
| `VREFL_ANA` | ADCs reference Low | 0.0 | | | |
