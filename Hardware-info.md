Microcontroller: Atmel ATSAMD20 E15A-U [Datasheet](https://www.mouser.co.uk/datasheet/2/268/SAM_D20_Family_Data_Sheet_DS60001504-2934393.pdf)

Battery Management IC:  Texas Instruments BQ7693 U03 [Datasheet](https://www.ti.com/lit/ds/slusbk2i/slusbk2i.pdf)  
**NB: This version requires a CRC byte if writing registers.**

Mosfet for low side switching - Nexperia PSMN1R0-40YLD N-channel 40 V, 1.1 mΩ, 280 A logic level MOSFET [Datasheet](https://assets.nexperia.com/documents/data-sheet/PSMN1R0-40YLD.pdf)

Current shunt resistor: 0.001 Ohm (R12, R001) for measuring pack current consumption

Two thermistors to monitor pack temperature  (RT1, RT2)

The way the pack works is quite clever - the microcontroller can put the BMS IC to SHIP mode (ultra low power consumption), which turns off the 3v3 rail, meaning the MCU is powered down.  The BMS is woken up by either a powered charger being connected (as +v appears on the charge connector, it wakes the BMS from sleep), or by the trigger being pulled. As the BMS wakes, it brings up the 3v3 rail, waking the MCU!