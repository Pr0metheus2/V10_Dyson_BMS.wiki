Annotated series of I2C traffic on pulling vac trigger.

`Write SYS_CTRL2 (0x05) – 0x40`  - CC_EN - coulomb counter

`Write SYS_CTRL1 (0x04) - 0X18` - ADC_EN = 1, TEMP_SEL = 1

`Write PROTECT1  (0x06) - 0x9F` RSNS=1, SCD_D1 = 1, SCD_D0 SCD_T2 SCD_T1 SCD_T0 =1 - short circuit discharge delay = 400uS, : Short circuit in discharge threshold setting = 200mV

`Write PROTECT2 (0x07) - 0x04` Overcurrent in discharge delay setting = 8mS, : Overcurrent in discharge threshold setting = 39mV

`Write SYS_CTRL2 (0x05) - 0x42` - CC_EN- coloumb counter, DSG_ON =1 **(enable battery output FET)**

`Write PROTECT2 (0x07) - 0x04` Overcurrent in discharge delay setting = 8mS, : Overcurrent in discharge threshold setting = 39mV **(repeat!)**

`Write PROTECT1 (0x06) - 0x82` - RSNS=1, short circuit disc delay = 70uS, short circuit threshold setting = 44mV

**Repeating block here:**

Read SYS_STAT (0x00) - got 0x80 - CC_READY = 1

Write SYS_STAT (0x00) - 0x80 (clears any other status bits)

Read CC_HI (0x32) - got 0xFC 0xB8 0xE1 (3 bytes) what's the last one??

Read VC1_HI -> 30ish bytes...
