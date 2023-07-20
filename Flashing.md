# Identifying and preparing connection

After dismantling the battery, identify the pinheader on the side of the circuit board.

The pins are as shown below: (Check the square pin for orientation)

![v10-pinouts-closeup](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/c09138cd-342d-41ec-b5cb-d595553c9719)

They are covered in a thin layer of lacquer, which can be removed with a small abrasive fibreglass pencil, or very carefully with some fine wet-and-dry sandpaper or similar.  Once this is done, you can connect wires to the pads - I found it easiest and most reliable to solder wires to them.

You may or may not need the 3v3 pin depending on your programmer - if you're using an Atmel-ICE programmer, you will need it for VSense (sense voltage).  If you're using a Raspberry Pi, you do not need to connect to it.

**Caution:** Remember, these pins are 'live' all the time, as are the battery pack terminals - make sure nothing shorts (especially to the 18650 terminals) or you are likely to kill the microcontroller.

# Programming using SWD-capable programmer (eg Atmel ICE) and Microchip Studio 

You need a working installation of Microchip Studio (you can obtain it for free at:  - during installation, you need to select support for SAMD20 architecture, but not the others).

The microcontroller is locked, with the security bit set, so the first job is to unlock it (this will erase the existing firmware completely).   

Once you have the programmer connected and Microchip studio loaded, wake the pack from sleep by pressing the black trigger-button on the top.  Under Tools->Device Programming, select your programmer in the Tool, pulldown, set Device as ATSAMD20E15, Interface as SWD and click Apply. 
 
![image](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/f4a871e9-be90-49ae-b688-3175e48f79a4)


Once this is done, you can compile and upload the firmware.  

# Programming using a Raspberry PI (via GPIO pins)

Coming soon - proven to work, SD card image will be produced!