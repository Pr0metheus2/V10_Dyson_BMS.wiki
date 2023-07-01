Annotated series of I2C traffic on pulling vac trigger.

`Write SYS_CTRL2 (0x05) – 0x40`  - CC_EN - coulomb counter

`Write SYS_CTRL1 (0x04) - 0X18` - ADC_EN = 1, TEMP_SEL = 1

`Write PROTECT1  (0x06) - 0x9F` RSNS=1, SCD_D1 = 1, SCD_D0 SCD_T2 SCD_T1 SCD_T0 =1 - short circuit discharge delay = 400uS, : Short circuit in discharge threshold setting = 200mV

`Write PROTECT2 (0x07) - 0x04` Overcurrent in discharge delay setting = 8mS, : Overcurrent in discharge threshold setting = 39mV

`Write SYS_CTRL2 (0x05) - 0x42` - CC_EN- coloumb counter, DSG_ON =1 **(enable battery output FET)**