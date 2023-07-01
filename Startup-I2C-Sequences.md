Annoated series of I2C traffic on battery 'startup' - ie on resetting the MCU.

`Write SYS_CTRL2 (0x05) – 0x00 (charge/discharge FETs off)`

`Read ADCGAIN register (0x50) – 0x95 `

`Read ADCGAIN2 (0x59) - 0xA3`

`Write PROTECT1 (0x06) - 0x82` (RSNS - enabled 0x01, 200microsecond Short circuit in discharge delay)`
