## The PU-7 mainboards can be found in:
* Japanese release consoles SCPH-1000 and SCPH-3000

### You have to disassemble the Playstation 1 completely to get to the mainboard. PLEASE REMOVE ALL CABLES FROM THE POWER SUPPLY. MAKE SURE THAT THE POWER CORD IS DISCONNECTED!
## 1. Search for a 100 pin IC is labeled CXD2516Q. You will find it in the upper left corner. See picture below

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_01.png" width=70% height=70%>

### (Remember the purple area as well. We will get to it later in this guide. For now we'll focus on the red area.)

## 2. Find the chip labeled CXD2516Q as shown in the picture. Please make sure it has this name on it, otherwise this guide does not apply. It needs to have the following pins lifted: 11, 14, 18 and 72. Please make sure that only the shown pins are lifted.

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_02.png" width=70% height=70%>

## 3. Please be careful not to damage the mainboard when lifting pins. Use a needle or x-acto knife and a fine soldering tip to simply touch the pin and apply some heat, then gently lift it from underneath using the needle or blade.

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_03.png" width=70% height=70%>

## 4. Please make sure that you have lifted the pins completely. They should not have contact with the motherboard, nor with each other.

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_04.png" width=70% height=70%>

## 5. Now we'll get to the purple area on the mainboard top side. In this area you can see the 67mhz oscillator. You need to desolder/remove the small resistor and the filter. They are marked in the picture below.

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_05.png" width=70% height=70%>

### We are now finished with the top side of the mainboard; turn it bottom side up. Here, 3 resistors have to be desoldered and then the Quick Solder Board (QSB) installed.

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_06.png" width=70% height=70%>

## 6. First we need to desolder the 3 resistors as shown

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_07.png" width=50% height=50%>

## 7. Place the QSB on the mainboard as shown, the yellow markings help with the alignment. 

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_08.png" width=50% height=50%>

## 8. Connect the APLL (violet) and LIDSW (yellow) pad from the QSB to the marked location. Please ensure that the cable does not run over the metal areas where the shield could crush it.

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_09.png" width=60% height=60%>

### It should look like this:

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_10.png" width=50% height=50%>

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_11.png" width=50% height=50%>

## 9. The difficult part is now finished, connect the flex cable to the cable holder on the QSB (blue side up) and close the cable holder. 

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_12.png" width=40% height=40%>

## 10. When this is done you can lead the flex cable to the top side. Attaching a single layer adhesive tape to the flex at the edge is recommended. 

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_13.png" width=70% height=70%>

### Next you can fold the flex like this. Make sure that the cable does not slip out of place. Route the flex cable through the hole and carefully apply back the top shield.

### These steps are necessary to prevent the flex cable from pinching and taking damage during installation.

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_14.png" width=70% height=70%>

## 11. Prepare the PCB and push all 3 spacers into the xStation board. If you look at it from above they can be found in:
### - the lower middle (right next to the ESP32)
### - the upper right corner
### - the upper left corner.
**(The spacers are a bit too long for installation in a PU-7. We recommend that you shorten them a bit, so that the xStation pcb rests securely.)**

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_15.png" width=40% height=40%>

## 12. Now grab the other side from the flex cable and carefully connect it to the cable holder on the xStation. When it is done you have to fold the flexcable a bit. Folding it like this is best:

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_16.png" width=50% height=50%>

## 13. Mount the xStation on the posts of the original Disc Drive. It should look like this:

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_17.png" width=50% height=50%>

### When everything is ready, you have to reassemble the Playstation 1 in reverse order.

## A freshly installed xStation: 

<img src="https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-7/pu7_18.jpg" width=70% height=70%>

### You may want to secure the xStation using the old rubber feet, or install a 3D printed SD card mount
* https://github.com/x-station/xstation-releases/wiki/using-rubber-feet-to-secure-the-xStation,-optional-sd-card-extender

### If you want to use an SD card extender, please check this important information
* https://github.com/x-station/xstation-releases/wiki/important-installation-information-for-3D-printed-SD-card-mount