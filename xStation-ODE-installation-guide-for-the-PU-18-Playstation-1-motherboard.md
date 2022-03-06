## PU-18 Mainboards can be found in:
* All SCPH-5001
* All SCPH-5501 – 5503
* All SCPH-5552
* (very rarely) SCPH-7001 – 7003

### You have to disassemble the Playstation 1 completely to get to the mainboard. PLEASE REMOVE ALL CABLES FROM THE POWER SUPPLY. MAKE SURE THAT THE POWER CORD IS DISCONNECTED!
## 1. Search for IC701. IC701 is labeled CXD2545Q. You will find it in the lower right corner. See picture below

![1](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_01.png)

## 2. From IC701 (CXD2545Q) you have to lift the following pins: 46, 47, 56, 74, 77,78 and 80. Please make sure that only the shown pins are lifted.
![2](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_02.png)

## 3. Please be careful not to damage the mainboard when lifting pins. Use a needle or x-acto knife and a fine soldering tip to simply touch the pin and apply some heat, then gently lift it from underneath using the needle or blade. (In the picture I have turned the mainboard to get easier access to the pins
![3](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_03.png)

## 4. Please make sure that you have lifted the pins completely. They should have no contact with the motherboard
![4_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_04.png)

## 5. We are now finished with the top of the mainboard; turn it bottom side up. Now you have to solder the Quick Solder Board (QSB). Focus on the area marked below.
![5](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_05.png)

## 6. The positioning is kept very simple and can already be seen at the solder pads of the QSB. Simply place the QSB on the mainboard as shown, the yellow markings make it clear again. 
![IMG_3113](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_06.png)

## 7. Before soldering, the via pads on the left and on the right (yellow circle marked in the picture above) need to be lightly scratched.
![7](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_07.png)

### After preparing it should look like this: 
**- on the left**
![8](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_08.png)
**- on the right:**
![9](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_09.png)

## 8. Now you have to desolder/remove one small resistor, which is located next to the OSC V67.737 KDS813 in the purple box.
![10](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_10.png)

## 9. The small resistor (marked in violet) has to be removed.
![9_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_11.png)

## 10. Finally, you have to connect the APLL pad from the QSB to the marked location, above the desoldered resistor. (See enlargement)
![10_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_12.png)

## 11. The difficult part is now finished, but the lower part of the PS1 case still needs to be prepared. Cut off the small plastic pin marked below in red. This is necessary to prevent the flex cable from breaking during installation.
![11_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_13.png)

## 12. Now you have to connect the flex cable to the cable holder on the QSB. (blue side up) and close the cable holder. When this is done you can lead the flex cable outside
![12_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_14.png)

## 13. To ensure that the cable sits correctly route it through the slot on the top shield. 
![13_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_15.png)

## 14. Prepare the PCB and push all 3 spacers into the xStation board. If you look at it from above they can be found in:
### - the lower right corner
### - the upper right corner
### - the upper left corner.
![14_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_16.png)

## 15. Now grab the other side from the flex cable and carefully connect it to the cable holder on the xStation. When it is done you have to fold the flexcable a bit. Folding it like this is best:
![15_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_17.png)

## 16. Mount the xStation on the posts of the original Disc Drive. It should look like this:
![16_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_18.png)

### When everything is ready, you have to reassemble the Playstation 1 in reverse order.

## A freshly installed xStation: 
![17_pu18](https://github.com/x-station/xstation-releases/blob/main/install_pics/PU-18/pu18_19.png)

### You may want to secure the xStation using the old rubber feet, or install a 3D printed SD card mount
* https://github.com/x-station/xstation-releases/wiki/using-rubber-feet-to-secure-the-xStation,-optional-sd-card-extender

### If you want to use an SD card extender, please check this important information
* https://github.com/x-station/xstation-releases/wiki/important-installation-information-for-3D-printed-SD-card-mount