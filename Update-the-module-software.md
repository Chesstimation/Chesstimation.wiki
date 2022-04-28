# Prerequisites

* Software to flash the firmware to the module:
[ESP-Flasher](https://github.com/Jason2866/ESP_Flasher/releases) (select the appropriate version for your computer)
* Installed USB Driver for CH340 chip (see [USB-Driver](https://github.com/Chesstimation/OpenMephisto/wiki/USB-Driver))
* USB Cable to connect the module to your computer

# Process
* connect the module to your computer using the USB cable. (It is recommended to remove the module from your Mephisto board before flashing the module.)
* Start the ESP-Flasher software
* under "Serial port" you should see the port to which the Open Mephisto module is connected. Select this serial port.
* Then under "Firmware" you need to locate the appropriate firmware for the module, e.g. "20220306-OpenMephisto-LolinD32-PicoTFT.bin"
* finally click "Flash ESP" and the process to update the software is started. This will take approx. 1 minute.
