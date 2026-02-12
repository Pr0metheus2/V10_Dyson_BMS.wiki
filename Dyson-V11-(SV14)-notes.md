**Please note that my firmware **does not** support V11 packs presently, as the serial protocol is different, and has not yet been reverse engineered.   Once it has been figured out, I'll update this page.  In the meantime, if you beat me to it - great, please submit a pull request :-)**

Pack hardware is quite similar, with an upgraded low-power version of the SAMD20 and the same BMS IC.

The pack uses the same programming/serial debug header pinout as the SV12 (V10) that this firmware uses.

There are a number of differences, which prevents the firmware from working properly, if flashed onto the SV14.

These differences are:

* Doesn't have the same LED setup - has a pair of blue LEDs, rather than the status LEDs.  This is because the cleaner has its' own screen, so can show problems there.   The two LEDs are wired as follows - the one on the right is wired up to the LED_ERR pin, and the other one on the left is wired up to the LED_BLOCKED pin

* Different serial comms - more complicated serial communication protocol with the cleaner.

* The charging control pin is wired onto a different pin.  It is wired up to PIN_PA01.

So, by making a couple of simple changes to config.h to use the adapted charge pin, it's possible to charge the pack.
However, until the serial protocol is figured out, it won't operate the cleaner.

What I have noticed with a few experiements on an original FW pack, which might give some clues how it works:

The red wire on the serial connector is bidirectional data - but it's easiest to tap the data at the cleaner end (in my experiments, so far) - see Issues for details.

The pack comms must be more sophisticated, (as well as with better security), because the screen displays battery lifespan, so it must know the state of the pack's coulomb counter at the very least.

The 0x12 delimited packet series with a 4 byte rolling code (the last 4 bytes of each packet before the 0x12) format still continues.

