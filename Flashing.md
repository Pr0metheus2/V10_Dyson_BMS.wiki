> [!WARNING]
> **Unlocking the SAMD20 microcontroller for flashing removes security protection, which completely erases the original chip.**
> There is (intentionally) no way to back up or restore the stock firmware—this is a one-way process!

---

# Identifying and Preparing Connections

## Option 1: Drilling Pin Holes (Without Opening Case)

You can access the programming pins through drilled holes without disassembling the housing *(click any image to view full resolution)*.

> [!NOTE]
> RST pin hole is needed when flashing by using RaspberryPi. WCH-LinkE does not need RST pin to be connected. However, this pin is important when battery freezes (see Warning below).

> [!CAUTION]
> Be careful and do not touch BMS with drillbit!

> [!TIP]
> During flashing, keep pressuse on probes with fingers to avoid loose connection.
>
> Remember to wake up the battery by briefly pressing the trigger before updating the firmware.

> [!WARNING]
> DO NOT wake up battery while GND, SWDIO and SWCLK are connected with the flasher - battery can freeze and will not respond neither to trigger, nor the charger. If that happens, don't worry. Connect RESET/RST to GND through a 330 Ω to 1 kΩ resistor for 1 sec.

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
> **3.3V Pin Warning:** Only required if your programmer needs VSense (e.g., Atmel-ICE). **Do not connect 3.3V if using a Raspberry Pi or WCH-LinkE!**

---

# Flashing with a Raspberry Pi (Recommended)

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
> Flashing via OpenOCD with a `WCH-LinkE` adapter is **only possible after the chip has already been unlocked** via Raspberry Pi or Atmel-ICE (clone programmers cannot handle the internal RST pin reset sequence required for unlocking).

Flashing script is located in the `Documents` folder. WCH-LinkE Programmer Available [Here](https://www.aliexpress.com/item/1005004881582037.html).

**Wiring:** Connect only **SWDIO**, **SWCLK**, and **GND**.

![WCH Link Programmer](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/WCH-LinkE.png)
![WCH Link Pinout](https://github.com/Pr0metheus2/V10_Dyson_BMS/raw/main/V10_BMS/documents/WCH-LinkE_pinout.png)