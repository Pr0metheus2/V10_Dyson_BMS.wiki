> [!WARNING]
> **Unlocking the SAMD20 microcontroller for flashing removes security protection, which completely erases the original chip.**
> There is (intentionally) no way to back up or restore the stock firmware—this is a one-way, irreversible process!

---

# Identifying and Preparing Connections

## Option 1: Drilling Pin Holes (Without Opening Case)

You can access the programming pins through drilled holes without disassembling the housing *(click any image to view full resolution)*.

> [!NOTE]
> RST pin hole is needed when flashing by using RaspberryPi. WCH-LinkE does not need RST pin to be connected. However, this pin is important if battery freezes (see Warning below).

> [!CAUTION]
> Be careful and do not touch BMS with drillbit!

> [!TIP]
> During flashing, keep pressuse on probes with fingers to avoid loose connection.
>
> Remember to wake up the battery by briefly pressing the trigger before updating the firmware.

<details>
<summary><b>📸 View Drilling Guide Photos (Click to Expand)</b></summary>

<br>

| | |
| :---: | :---: |
| [![IMG_1509](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1509.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1509.png) | [![IMG_1510](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1510.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1510.png) |
| [![IMG_1511](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1511.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1511.png) | [![IMG_1512](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1512.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1512.png) |
| [![IMG_1513](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1513.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1513.png) | [![IMG_1514](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1514.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1514.png) |
| [![IMG_1515](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1515.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1515.png) | [![IMG_1516](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1516.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1516.png) |
| [![IMG_1517](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1517.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1517.png) | [![IMG_1518](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1518.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1518.png) |
| [![IMG_1521](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1521.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/pinholes/IMG_1521.png) |
</details>

---

## Option 2: Disassembling the Battery Case

After dismantling the battery, locate the pin header on the side of the circuit board (use the square pin to verify orientation):

![BMS Wiring Pinout](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/BMS_wiring.png)

The pads are covered in a protective lacquer layer (not all models). Gently scrape it off using a fiberglass abrasive pencil or fine wet-and-dry sandpaper before soldering/connecting wires.

> [!CAUTION]
> **Short Circuit Danger:** These pins (and 18650 terminals) are live at all times! Ensure no tools or stray wires short any pads, or you will destroy the microcontroller.
>
> **3.3V Pin Warning:** Only required if your programmer needs VSense (e.g., Atmel-ICE). **Do not connect 3.3V if using a J-Link, Raspberry Pi or WCH-LinkE!**

---

# Flashing with SEGGER J-Link (Recommended)

**Install:** [SEGGER J-Link Software](https://www.segger.com/downloads/jlink/) (tested on v9.66, however, the latest version should be OK). The supplied scripts expect `JLink.exe` at `C:\Program Files\SEGGER\JLink\JLink.exe`.

**Buy:** J-Link OB ARM programmer (€3) [from HERE](https://www.aliexpress.com/item/1005005817249221.html?aff_fcid=376a0cb642c74959b9e170214a163f51-1786524135796-03965-_DB4H8lx&tt=CPS_NORMAL&aff_fsk=_DB4H8lx&aff_platform=shareComponent-detail&sk=_DB4H8lx&aff_trace_key=376a0cb642c74959b9e170214a163f51-1786524135796-03965-_DB4H8lx&terminal_id=42cda7cc412341faa885bda949888beb&afSmartRedirect=y/).

<details>
<summary><b>📸 View product pictures (Click to Expand)</b></summary>

<br>

| | |
| :---: | :---: |
| [![Segger_J-Link.png](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Segger_J-Link.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Segger_J-Link.png) | [![Segger_J-Link_sides.png](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Segger_J-Link_sides.png)](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Segger_J-Link_sides.png) | 

</details>

---

> [!NOTE]
> The J-Link script for flashing `JLink_Flash_BMS.bat` is in [V10_BMS/documents/Flashing/JLink/](https://github.com/Pr0metheus2/V10_Dyson_BMS/blob/main/V10_BMS/documents/Flashing/JLink/JLink_Flash_BMS.bat). Download this file to your local folder together with `V10_BMS_2_*.elf` firmware from the [Release](https://github.com/Pr0metheus2/V10_Dyson_BMS/releases) section.

**Wiring:** Connect `SWDIO`, `SWCLK` and `GND`. Do not connect the J-Link `VCC` (3.3V) output to the pack.

## First flash of a factory-secured pack

1. Wake the pack with the trigger.
2. Run `JLink_Flash_BMS.bat`.
3. J-Link displays **"Error: Cannot read register..."** and  **"Flashing FAILED"**. BMS goes into halt state, but that's fine. Run `JLink_Flash_BMS.bat` again.
3. J-Link displays **"Secured Atmel SAMD device detected"** and warns that unsecuring performs a mass erase. Select **Yes**.
4. J-Link erases the original locked firmware, clears the security bit, and flashes the newest `V10_BMS_*.elf` file.
Programming takes several seconds only. 

## Later firmware updates

For an already-unlocked pack, wake it with the trigger and run `JLink_Flash_BMS.bat`. No erase confirmation should be needed.

---

# Flashing with a Raspberry Pi

The Autoflash image supports all Raspberry Pi models (including Pi 4).

1. Download the Raspberry Pi Autoflash image from [Releases](https://github.com/Pr0metheus2/V10_Dyson_BMS/releases).
2. Unzip and flash the image onto an SD card using [BalenaEtcher](https://etcher.balena.io/).
3. Connect the pack to the Pi's GPIO pins:

![Raspberry Pi Wiring](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/RaspberryPi_wiring.png)

4. Insert the card, wake the battery pack by pressing the black lever/button, and power up the Pi.
5. Boot and programming take several minutes. Completion is indicated by an LED sequence on the pack.

---

# Flashing with an SWD Programmer (Microchip Studio)

1. Install [Microchip Studio](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio) (select **SAMD20 architecture** during installation).
2. Connect programmer, open Microchip Studio, and wake the pack.
3. Under **Tools $\rightarrow$ Device Programming**, set:
   * **Tool:** *Your Programmer*
   * **Device:** `ATSAMD20E15`
   * **Interface:** `SWD` $\rightarrow$ Click **Apply**.

![Device Programming Menu](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Atmel-ICE.png)

4. Clicking **Read** will throw a security warning because the chip is locked:

![Security Error](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Atmel-ICE-error.png)

5. Go to the **Memories** tab and click **Erase now**:

![Erase Chip](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Atmel-ICE-2.png)

6. Once erased, read the Device Signature to verify:

![Device Specs](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/Atmel-ICE-3.png)

7. Compile and flash the project file by selecting **Debug $\rightarrow$ Start without debugging** (`Ctrl+Alt+F5`).

---

# Flashing with OpenOCD & WCH-LinkE

> [!NOTE]
> Flashing via OpenOCD with a `WCH-LinkE` adapter is **only possible after the chip has already been unlocked**. It cannot perform the initial erase/unlock with the tested WCH-LinkE setup.

> [!WARNING]
> DO NOT wake up battery while GND, SWDIO and SWCLK are connected with the flasher - battery can freeze and will not respond neither to trigger, nor the charger. If that happens, don't worry. Connect RESET/RST to GND through a 330 Ω to 1 kΩ resistor for 1 sec.

Use `V10_BMS/documents/Flashing/OpenOCD/OpenOCD_Flash_BMS.bat`. It includes `openocd.exe`, its required scripts, and selects the newest `V10_BMS_*.elf` in that folder. WCH-LinkE programmer available [here](https://www.aliexpress.com/item/1005004881582037.html).

**Wiring:** Connect only **SWDIO**, **SWCLK**, and **GND**. Do not power the pack from the probe's 3.3 V output.

1. Wake the pack with the trigger.
2. Run `OpenOCD_Flash_BMS.bat`.

![WCH Link Programmer](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/WCH-LinkE.png)
![WCH Link Pinout](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/WCH-LinkE_pinout.png)
