Microcontroller: Atmel ATSAMD20 E15A-U [Datasheet](https://www.mouser.co.uk/datasheet/2/268/SAM_D20_Family_Data_Sheet_DS60001504-2934393.pdf)

Battery Management IC:  Texas Instruments BQ7693 U03 [Datasheet](https://www.ti.com/lit/ds/slusbk2i/slusbk2i.pdf)  
**NB: This version requires a CRC byte if writing registers.**

Mosfet for low side switching - Nexperia PSMN1R0-40YLD N-channel 40 V, 1.1 mΩ, 280 A logic level MOSFET [Datasheet](https://assets.nexperia.com/documents/data-sheet/PSMN1R0-40YLD.pdf)

MV393I voltage comparator [Datasheet](https://pdf1.alldatasheet.com/datasheet-pdf/view/177043/TI/MV393I.html)

Current shunt resistor: 0.001 Ohm (R12, R001) for measuring pack current consumption

Two thermistors to monitor pack temperature  (RT1, RT2)

Pinout for the main programing header P13:

RESET
PA31 SWDIO
PA30 SWCLK
PA00
PA11
PA10
GND
Vdd (SQUARE PIN)


Connection to status LEDs:

`#define LED_FILTER PIN_PA01`

`#define LED_BLOCKED PIN_PA00`

`#define LED_ERROR PIN_PA19 `



`//Battery charge/discharge indicators`

`#define LED_BAT_LO PIN_PA25`

`#define LED_BAT_MED PIN_PA24`

`#define LED_BAT_HI PIN_PA18`