# Identifying and preparing connection

After dismantling the battery, identify the pinheader on the side of the circuit board.

The pins are as shown below: (Check the square pin for orientation)

![v10-pinouts-closeup](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/c09138cd-342d-41ec-b5cb-d595553c9719)

They are covered in a thin layer of lacquer, which can be removed with a small abrasive fibreglass pencil, or very carefully with some fine wet-and-dry sandpaper or similar.  Once this is done, you can connect wires to the pads - I found it easiest and most reliable to solder wires to them.

You may or may not need the 3v3 pin depending on your programmer - if you're using an Atmel-ICE programmer, you will need it for VSense (sense voltage).  If you're using a Raspberry Pi, you do not need to connect to it.

**Caution:** Remember, these pins are 'live' all the time, as are the battery pack terminals - make sure nothing shorts (especially to the 18650 terminals) or you are likely to kill the microcontroller.