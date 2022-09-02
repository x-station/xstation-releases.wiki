## The EARLY PU-8 mainboards can be found in:
* some SCPH-1001 and SCPH-1002

If you are not sure if you have a EARLY or LATE-PU-8, please check this side:
https://github.com/x-station/xstation-releases/wiki/detailed-differences-between-EARLY-PU-8-and-LATE-PU-8-mainboards

### You have to disassemble the Playstation 1 completely to get to the mainboard. PLEASE REMOVE ALL CABLES FROM THE POWER SUPPLY. MAKE SURE THAT THE POWER CORD IS DISCONNECTED!
## 1. Search for IC309 - IC309 is labeled CXD2510Q. You will find it in the upper left corner. See picture below

![1](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_01.png)

### (Remember the purple area as well. We will get to it later in this guide. For now we'll focus on the red area.)

## 2. IC309 (CXD2510Q) needs to have the following pins lifted: 44, 63, 66 and 69. Please make sure that only the shown pins are lifted.

![2](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_02.png)

## 3. Please be careful not to damage the mainboard when lifting pins. Use a needle or x-acto knife and a fine soldering tip to simply touch the pin and apply some heat, then gently lift it from underneath using the needle or blade.

![3](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_03.png)

## 4. Please make sure that you have lifted the pins completely. They should not have contact with the motherboard, nor with each other.

![4](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_04.png)

## 5. Now we'll get to the purple area on the mainboard top side. In this area you can see the 67mhz oscillator. You need to desolder/remove the small resistor and the filter. They are marked in the picture below.

![5](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_05.png)

### We are now finished with the top side of the mainboard; turn it bottom side up. Here, 3 resistors have to be desoldered and then the Quick Solder Board (QSB) installed.

![6](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_06.png)

## 6. First we need to desolder the 3 resistors as shown

![7](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_07.png)

## 7. Place the QSB on the mainboard as shown, the yellow markings help with the alignment. 

![8](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_08.png)

## 8. Connect the APLL (violet) and IO35 (yellow) pad from the QSB to the marked location. Please ensure that the cable does not run over the metal areas where the shield could crush it.

![9](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_09.png)

### It should look like this:

![10](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_10.png)

![11](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_11.png)

## 9. The difficult part is now finished, but the lower part of the console shell still needs to be prepared. Clip off the small plastic pin marked below in red. This is necessary to prevent the flex cable from pinching and taking damage during installation.

![12](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_12.png)

## 10. Connect the flex cable to the cable holder on the QSB (blue side up) and close the cable holder. When this is done you can fold the flex cable to the right, as shown.

![13](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_13.png)

## 11. To ensure that the cable sits correctly route it through the slot on the top shield.

![14](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_14.png)

## 12. Prepare the PCB and push all 3 spacers into the xStation board. If you look at it from above they can be found in:
### - the lower middle (right next to the ESP32)
### - the upper right corner
### - the upper left corner.
**(The spacers are a bit too long for installation in a PU-8. We recommend that you shorten them a bit, so that the xStation pcb rests securely.)**

![15](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_15.png)

## 13. Now grab the other side from the flex cable and carefully connect it to the cable holder on the xStation. When it is done you have to fold the flexcable a bit. Folding it like this is best:

![16](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_16.png)

## 14. Mount the xStation on the posts of the original Disc Drive. It should look like this:

![17](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_17.png)

### When everything is ready, you have to reassemble the Playstation 1 in reverse order.

## A freshly installed xStation: 

![18](https://github.com/x-station/xstation-releases/blob/main/install_pics/EARLY_PU-8/epu8_18.png)

### You may want to secure the xStation using the old rubber feet, or install a 3D printed SD card mount
* https://github.com/x-station/xstation-releases/wiki/using-rubber-feet-to-secure-the-xStation,-optional-sd-card-extender

### If you want to use an SD card extender, please check this important information
* https://github.com/x-station/xstation-releases/wiki/important-installation-information-for-3D-printed-SD-card-mount