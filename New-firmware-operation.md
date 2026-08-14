## Startup and sleep

When the pack wakes from sleep due to trigger pressed, it will show battery charge level. When wake up due to charger connected, it will show battery level and breathing charging light.
After 60 seconds with no events (i.e. trigger, plugging in charger, the battery goes into sleep mode where it consumes a minimal standby current.

## Operation

When in operation, the pack will display the battery state of charge using the charge LEDs.  It does this by using the 'Coulomb counter' feature of the BMS IC.

In order for 'Coulomb counter' to work properly, battery needs to be calibrated from a full discharge to full charge cycle, so it can display state of charge accurately. Please, **do a full discharge/charge cycle after firmware flash**. This applies to the first/initial unlock/flash only. When upupdating firmware, this step is not required.

Each LED indicates a 1/3 of the battery capacity remaining - so, 1 led indicates ~1/3 of the battery capacity is remaining.  This is how much charge can leave the battery before a cell will reach the low-cutoff voltage, and the pack will then not discharge any further.

The other error LEDs (filter not present/seated correctly, and obstruction) will illuminate as expected when the vacuum cleaner reports them over the UART link.  

### Voltages  

The pack will stop discharging and go back to Standby state if trigger is released.
Once the battery is in a low voltage state (ie flat) it will not discharge further, and will need to be recharged before it can be used again. In this case, if any cell reaches 2.5V, battery shows Blue #1 flashing 5 times. This pattern repeats while the trigger remains pressed.

## Charging

When the pack is charging, the segments will illuminate in sequence to indicate the state of charge (again, based on the coulomb counter BMS feature).  

Once the highest cell in the pack hits 4.15V, the pack will pause charging for 30 seconds and then resume charging if the cell voltages have stabilised <4.15V.    After 10 pauses in total, charging will be terminated.  NB: Clearly, this means that if cells are significantly out of balance, pack capacity will be reduced.

If the charger is disconnected while charging is in progress, a series of brief red flashes will show if the pack is out of balance.  If no red flashes show, the pack is well balanced, with highest and lowest cell voltage within 50mV of each other.
Each red flash (if shown) indcates a 50mV difference between highest and lowest cell voltages. However, one red flash is still not a problem, if cells are healthy, it should dissapear after battery fully charged. 

Once charging is terminated, the pack will display the full charge LED for 60 sec. and go to sleep mode. Charging will not restart again unless the charger is removed and reconnected. If charged is disconnected during charging or after charging done (within 1 min.), battery will display LED welcome message (all LEDs will flash briefly in fast sequence).

## Viewing Total Battery Capacity and Firmware Version

* **Note 1:** Trigger input is ignored during display and until released, preventing retriggering.
* **Note 2:** Trigger gestures for learned total battery capacity and firmware version are available only during active charging

### 1. Learned Total Battery Capacity
**Gesture:** Hold trigger for ~5 seconds.

* **Display format:** Shows `(total_pack_capacity / 10)` as three zero-padded digits using LEDs.
  * **Blue #1:** Thousands digit
  * **Blue #2:** Hundreds digit
  * **Blue #3:** Tens digit
* **Timing:** Each digit uses 250 ms flashes with 1-second pauses between sections.
  * *Example (1850 mAh):* **Blue #1** = 1 flash | **Blue #2** = 8 flashes | **Blue #3** = 5 flashes
  * *Example (2100 mAh):* **Blue #1** = 2 flashes | **Blue #2** = 1 flash | **Blue #3** = 0 flashes

---

### 2. Firmware Version
**Gesture:** Press trigger 5 times within 5 seconds.

* **Display format:**
  * **Blue #2:** Remains steady on as a version marker.
  * **Blue #1:** Flashes major version.
  * **Blue #3:** Flashes minor version.
* **Completion:** Ends with all LEDs off for 1 second before normal charging breathing resumes.
  * *Example (v1.8):* **Blue #1** = 1 flash | **Blue #2** = Steady | **Blue #3** = 8 flashes


## Error codes

If there's an error while charging or discharging, an error code sequence will be displayed by the red LED.  You can work out the error by the number of red flashes:

Number of red flashes and their meaning:

1. 	**BMS_ERR_PACK_OVERTEMP** Pack thermistor reading exceeded MAX_PACK_TEMPERATURE - default 60'C
2.	**BMS_ERR_PACK_UNDERTEMP** Pack is below -40 if attempting discharge, or -0 if attempting charge.
3.	**BMS_ERR_CELL_FAIL** A cell voltage is below 2V, so the pack will not attempt to charge or discharge, until it is replaced (or manually charged with a LiIon charger/PSU)
4.	**BMS_ERR_SHORTCIRCUIT** BMS detected short circuit
5.	**BMS_ERR_OVERCURRENT** BMS detected overcurrent fault
6.	**BMS_ERR_UNDERVOLTAGE** BMS detected undervoltage state
7.	**BMS_ERR_OVERVOLTAGE** BMS detected overvoltage state
8.	**BMS_ERR_I2C_FAIL** Unable to talk to the BQ7693 IC - probably fatal hardware error.

Releasing the trigger, or unplugging the charger, will clear the error.

Note:  If you have an error of one cell being undervolt (you can tell which one by looking at the pack UART debug output), despite the cell voltage being fine, check its' fuse on the PCB - if they blow, the firmware will see the input as floating, and the cell having no voltage.  See [this issue](https://github.com/davidmpye/V10_Dyson_BMS/issues/20)