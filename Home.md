# Welcome to the Unofficial Dyson V10 Battery Management System Firmware Page!

The purpose of this project is to produce replacement firmware for the Battery Management System (BMS) in Dyson V10 series vacuum cleaner battery packs (shown below).

![Dyson V10 BMS Board](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/9c3c997c-1c46-4f77-aa3a-e4a8f9b940f4)

### Why is this needed?
The original stock firmware permanently disables the pack if certain cell faults occur (such as cell imbalance >300mV). Even replacing the cells will not restore functionality, confining the battery permanently to eWaste. **This is not cool.**

In addition, the stock firmware requires serial communication with a Dyson vacuum cleaner—if no cleaner is connected, the pack will not output power. This replacement firmware removes that restriction, allowing you to use the pack as a standalone power source for other projects.

---

### What does this firmware allow?
* Unlock previously disabled packs
* Rebalance cells safely
* Replace worn-out battery cells
* Repurpose the pack for custom electronics or devices

> [!NOTE]
> **You don't even have to open the battery case to flash this firmware! Check out the [Flashing Guide](https://github.com/Pr0metheus2/V10_Dyson_BMS/wiki/Flashing) for details.

---

### Take Control of Your Packs!
You can reprogram the battery using just a Raspberry Pi with an automated process—see **[HERE](https://github.com/Pr0metheus2/V10_Dyson_BMS/wiki/Flashing#flashing-with-a-raspberry-pi-as-the-programmer)**.

![Dyson V10 Battery Pack](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/1e88cf50-33de-437f-a9fb-07bd52d1e4b9)