## What I know so far

The Dyson firmware does briefly enable pack output when the microswitch is triggered, but immediately disables it again UNLESS it receives a signal from the vacuum cleaner via the 2 pin separate connector on the outside of the pack.

Interestingly, a replacement pack I have (non genuine) doesn't disable output, and keeps it on permanently when microswitch pressed.

When the F/W decides the pack is dead, it stores this status permanently, and won't ever work again.   I am guessing, that as the microcontroller Dyson use does not have an EEPROM, and there is no EEPROM elsewhere on the board, it is using the EEPROM emulation that the microcontroller allows, and is storing the status on a page in the chip's internal FLASH memory.   Alas, as the microcontroller has code protection enabled, there's no way to read or modify this data, without wiping the entire controller, thus losing the stock firmware.

This means that you can't use the trick on earlier packs, and simply reset the EEPROM so the firmware doesn't know it's ever been disabled.

Therefore, the only solution I can see is to come up with a complete new firmware. (Watch this space...)