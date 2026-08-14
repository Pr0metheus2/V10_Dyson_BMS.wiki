## Startup and Sleep

When the pack wakes from sleep due to the trigger being pressed, it will show the battery charge level. When waking up due to a charger being connected, it will show the battery level and a breathing charging light.

After 60 seconds with no events (i.e. pressing the trigger or plugging in the charger), the battery enters sleep mode where it consumes minimal standby current.

---

## Operation

When in operation, the pack displays the battery state of charge using the LEDs. It calculates this using the 'Coulomb counter' feature of the BMS IC.

> [!NOTE]
> * In order for the Coulomb counter to work properly, the battery needs to be calibrated through a full discharge-to-charge cycle. Please **do a full discharge/charge cycle after the initial firmware flash**. This applies to the first/initial unlock/flash only. When updating firmware in the future, this step is not required.

Each LED indicates ~1/3 of the remaining battery capacity. This reflects how much charge can leave the battery before a cell reaches the low-cutoff voltage and stops discharging.

The other error LEDs (filter not present/seated correctly, and obstruction) will illuminate as expected when the vacuum cleaner reports them over the UART link.

### Voltages  

* The pack will stop discharging and return to the Standby state if the trigger is released.
* Once the battery is in a low voltage state (i.e. flat), it will not discharge further and must be recharged. 
* If any cell reaches **2.5V**, the battery flashes **Blue #1** 5 times. This pattern repeats as long as the trigger remains pressed.

---

## Charging

When the pack is charging, the segments illuminate in sequence to indicate the state of charge (based on the Coulomb counter feature).

* **Overvoltage Protection:** Once the highest cell in the pack hits **4.15V**, the pack pauses charging for 30 seconds and resumes if cell voltages stabilize below 4.15V. After 10 pauses in total, charging is terminated. *(Note: If cells are significantly out of balance, usable pack capacity will be reduced).*
* **Cell Balance Indicator:** If the charger is disconnected while charging is in progress, a series of brief **red flashes** indicates cell imbalance:
  * **No red flashes:** Pack is well balanced (highest and lowest cell voltages are within 50mV of each other).
  * **Red flashes:** Each flash indicates a **50mV difference** between the highest and lowest cells. *Note: A single red flash is normal and usually disappears once the battery fully charges.*
* **Completion:** Once charging terminates, the full charge LED remains on for 60 seconds before entering sleep mode. Charging will not restart unless the charger is disconnected and reconnected.
* **Welcome LED Animation:** Disconnecting the charger during or within 1 minute after charging triggers a brief welcome sequence (all LEDs flash rapidly in sequence).

---

## Viewing Total Battery Capacity and Firmware Version

> [!NOTE]
> * Trigger gestures are available **only during active charging**.
> * Trigger input is ignored while a gesture display is active and until released to prevent retriggering.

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

---

## 🚨 Error Codes

If an error occurs during charging or discharging, an error code sequence is indicated by the number of **red LED flashes**:

| Flashes | Error Code | Description |
| :---: | :--- | :--- |
| **1** | `BMS_ERR_PACK_OVERTEMP` | Pack thermistor reading exceeded max temp (default 60°C). |
| **2** | `BMS_ERR_PACK_UNDERTEMP` | Pack temperature is below -40°C (discharge) or 0°C (charge). |
| **3** | `BMS_ERR_CELL_FAIL` | A cell voltage is below 2V. Charging/discharging disabled until replaced or manually charged. |
| **4** | `BMS_ERR_SHORTCIRCUIT` | BMS detected a short circuit. |
| **5** | `BMS_ERR_OVERCURRENT` | BMS detected an overcurrent fault. |
| **6** | `BMS_ERR_UNDERVOLTAGE` | BMS detected an undervoltage state. |
| **7** | `BMS_ERR_OVERVOLTAGE` | BMS detected an overvoltage state. |
| **8** | `BMS_ERR_I2C_FAIL` | Unable to communicate with the BQ7693 IC (hardware error). |

> [!TIP]
> * Releasing the trigger or unplugging the charger clears the active error.
> * If you get an undervolt error on a single cell (visible via UART debug output) but the cell voltage checks out fine with a multimeter, inspect its **PCB fuse**. If blown, the firmware senses a floating input (0V). See [Issue #20](https://github.com/davidmpye/V10_Dyson_BMS/issues/20) for details.