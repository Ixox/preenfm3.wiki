Firmware and bootloader binaries can be downloaded from [the Release section in the github repo](https://github.com/Ixox/preenfm3/releases/).

# Flash the firmware

If your preenfm3 already has a firmware, then flashing a new version is easy.

* Remove the SD card and copy the new firmware on it at the root folder.
* Press the Menu Key (key 7), while switching one.
* Select the firmware you want to flash with the + and - Key.
* Flash by pressing button 1.
* Reboot

# Flash the bootloader

If your preenfm3 has never been flashed, you need to flash the bootloader which is a bit more complicated.  

You may need to flash the memory of the preenfm if it was not done before.

The following need to be done only once. Once the bootloader is flashed, you may boot into it (hold a key while turning on the preenfm2) and flash the firmwares from it.

## Flash the stm32H7 on Windows


The easiest solution on windows is to download [DfuSe](https://www.st.com/en/development-tools/stsw-stm32080.html) from STMicroelectronics. It contains the flash programm and the usb required drivers.

![DfuSe](https://github.com/Ixox/preenfm2/raw/master/flash/dfuse.png)

To have your preenfm3 visible in the top left "Available DFU devices" list, you have to enter bootloader mode.
1. Unplug the preenfm
2. Connect the boot0 pins of the preenfm3 with vcc
3. Plug the preenfm

Then in the "Upgrade or Verify Action" click on Chose, select the **pfm3_VERSION.dfu** that you [cand find here](https://github.com/Ixox/preenfm3/releases/tag/v0.90).
And click on Upgrade.

When it's done don't forget to reconnect the Boot0 to GND before turning off and back on your preenfm.


## Flash the stm32H7 on MacOs or Linux

On those platforms you'll have to use "dfu-util".

On linux create a new file  /etc/udev/rules.d/46-stm32.rules and add this content :
```
   ATTRS{idProduct}=="df11", ATTRS{idVendor}=="0483", MODE="664", GROUP="plugdev"
```

First follow steps 1,2,3 above to enter bootloader mode.

Then flash the bootloader at the adress 0×8000000. (run install_bootloader.cmd from the firmware zip file or from the current folder)

```
dfu-util -a0 -d 0×0483:0xdf11 -D p3_boot_1.01.bin -R -s 0×8000000
```

Flash the firmware at the adress 0×8020000.  (run install_firmware.cmd from the firmware zip file)

```
dfu-util -a0 -d 0×0483:0xdf11 -D p3_0.3.bin -R -s 0×8020000
```
