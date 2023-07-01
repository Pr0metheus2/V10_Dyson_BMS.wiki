Annoated series of I2C traffic on battery 'startup' - ie on resetting the MCU.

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
