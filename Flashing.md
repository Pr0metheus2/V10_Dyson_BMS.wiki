**Note:  Unlocking the SAMD20 microcontroller for flashing involves removing the security protection, which erases the chip.**
**There is (intentionally) no way to back up or restore the previous firmware, so it's a one-way journey!**

# Identifying and preparing connection

After dismantling the battery, identify the pinheader on the side of the circuit board.

The pins are as shown below: (Check the square pin for orientation)

![v10-pinouts-closeup](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/c09138cd-342d-41ec-b5cb-d595553c9719)

They are covered in a thin layer of lacquer, which can be removed with a small abrasive fibreglass pencil, or very carefully with some fine wet-and-dry sandpaper or similar.  Once this is done, you can connect wires to the pads - I found it easiest and most reliable to solder wires to them.

You may or may not need the 3v3 pin depending on your programmer - if you're using an Atmel-ICE programmer, you will need it for VSense (sense voltage).  If you're using a Raspberry Pi, you do not need to connect to it.

**Caution: Remember, these pins are 'live' all the time, as are the battery pack terminals - make sure nothing shorts (especially to the 18650 terminals) or you are likely to kill the microcontroller.**

# Flashing with a Raspberry Pi as the programmer

This should work with any generation of Raspberry Pi - 1/2/3/4, Zero/ZeroW/Zero2W.  It won't work with a Pi Pico Microcontroller though.

Download the Raspberry Pi Autoflash image from the project's [Releases section](https://github.com/davidmpye/V10_Dyson_BMS/releases/), unzip it and write it to an SD card (or MicroSD card, depending on what Pi you are using). 

Make connections between the pack and the Pi's GPIO pins as follows:

![image](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/c4199e5b-cb2e-439c-9759-37bef5978ee8)   

Image from [IOsoft.blog](https://iosoft.blog)

**NB You should not connect 3.3v, just the four pins above**

Insert the SD/MicroSD card into the Pi.

Wake up the battery pack by pushing the little black 'lever' on the top.

Power up the Pi.  If you have a monitor connected, it'll make it easier to see what is going on, especially if there is a problem, but it isn't _absolutely_ necessary.

Boot-up and programming takes several minutes - you'll know it's done because the pack will do a light sequence.  You can now disconnect the cables and power down the Pi.

# Flash with SWD capable programmer

You need a working installation of Microchip Studio - you can obtain it for free from: [Microchip Studio](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio)- during installation, you need to select support for SAMD20 architecture, but not the others.

The microcontroller is locked, with the security bit set, so the first job is to unlock it (this will erase the existing firmware completely).   

Once you have the programmer connected and Microchip studio loaded, wake the pack from sleep by pressing the black trigger-button on the top.  Under Tools->Device Programming, select your programmer in the Tool pulldown, Device as ATSAMD20E15, Interface as SWD and click Apply. 
 
![image](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/f4a871e9-be90-49ae-b688-3175e48f79a4)

If you click Read, you'll see a dialog like this:

![image](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/5be82c87-e13d-48c5-acdc-4b3f8f4fc69f)

This is because the Security bit is set.

To clear it (**which will ERASE the existing firmware**), go into the Memories tab, and click the ERASE NOW button:

![image](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/b0466a02-9222-492e-91b9-41c654d3ff1c)

If you see "Erase device OK", this has been successful.

Then, if you click the Read button next to the Device signature bar at the top, you'll see the following specs retrieved from the IC:

![image](https://github.com/davidmpye/V10_Dyson_BMS/assets/2261985/ab2495ce-e42d-4b03-8eb5-883b0ffc9e0b)

This means the chip is now unlocked, and ready for reprogramming!

Once this is done, you can compile and upload the firmware.   (I will produce tested and 'ready to go' binaries - probably around Aug 23)

For now, you'll have to build the project yourself.  Download the source code from the Git repository, and open the Project file using Microchip studio.
Under the Debug menu, select Start without debugging (Ctrl+Alt+F5).  

This will compile the code, and then upload it to the battery pack.
From now, you should be good to go.  
