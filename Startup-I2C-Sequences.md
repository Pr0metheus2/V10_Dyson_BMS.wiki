Annotated series of I2C traffic on battery 'startup' - ie on resetting the MCU.

`Write SYS_CTRL2 (0x05) – 0x00` (charge/discharge FETs off)

`Read ADCGAIN register (0x50) – 0x95 `

`Read ADCGAIN2 (0x59) - 0xA3`

`Write PROTECT1 (0x06) - 0x82` (RSNS - enabled, 200microsecond Short circuit in discharge delay)

`Write PROTECT2 (0x07) - 0x04` (Overcurrent in discharge delay 0ms, overcurrent in discharge threshold setting 39mV)

`Write PROTECT3 (0x08) - 0x00` (Undervoltage delay setting 1s, overvoltage delay setting 1s)

`Write OV_TRIP (0x09) - 0xAF` (Needs interpreting in context of ADCGAIN above)

`Write UV_TRIP (0x0A) - 0xAF` (as above)

`Write CELLBAL1 (0x01) - 0x00` Cell balancing DISABLED

`Write CELLBAL1 (0x02) - 0x00` Cell balancing DISABLED

`Write CC_CFG (0xOB) - 0x19` Magic value as per datasheet....

`Write SYS_CTRL2 (0x05) – 0x40` CC_EN (Bit 6): Coulomb counter continuous operation enable

`Write SYS_CTRL1 (0x04) - 0x18` ADC_EN Enable voltage and temperature ADC readings (also enables OV protection) + TEMP_SEL (Bit 3): TSx_HI and TSx_LO temperature source - =  Store thermistor reading in TSx_HI and TSx_LO (all thermistor ports)

`Write SYS_CTRL2 (0x05) – 0x40` CC_EN (Bit 6): Coulomb counter continuous operation enable - **repeat from above?**

`Read register SYS_STAT (0x00) - 0x80` - CC_READY - fresh coulomb counter reading available

`Write SYS_STAT (0x00) - 0x80` (will clear any error bits in register)

`Read CC_HI (0x32) - 0xFF, CC_LO (0x33) - 0xB1, UNKNOWN (0x34) - 0xFF`  CC - Always returned as an atomic value if both high and low registers are read in the same transaction (using address auto-increment).

## General repeating pattern for the section below.




This part seems to be repeated every few secs


Read VC1_HI (0x0C) + 39 bytes onwards - Cell voltages.
Calculated as V(cell) = GAIN x ADC(cell) + OFFSET 

`Write SYS_CTRL2 (0x05) – 0x40` CC_EN (Bit 6): Coulomb counter continuous operation enable - **repeat from above?**

`Read register SYS_STAT (0x00) - 0x80` - CC_READY - fresh coulomb counter reading available

`Write SYS_STAT (0x00) - 0x80` (will clear any error bits in register)

`Read CC_HI (0x32) - 0xFF, CC_LO (0x33) - 0xB1, UNKNOWN (0x34) - 0xFF`  CC - Always returned as an atomic value if both high and low registers are read in the same transaction (using address auto-increment).



