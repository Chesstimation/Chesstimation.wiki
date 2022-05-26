# Main Screen

On the main screen you see the chessboard to the left.
On the top right you see the battery status and below the "Open Mephisto" text you see a Bluetooth symbol when Bluetooth or Bluetooth LE is used or a USB symbol when the USB connection is used.

![](https://github.com/Chesstimation/OpenMephisto/blob/main/images/main-screen.jpg)

# Settings Screen

![](https://github.com/Chesstimation/OpenMephisto/blob/main/images/settings-screen.jpg)

On the top left of the settings screen you can choose between two different emulations:
1. Millennium/Chesslink
2. Certabo (w Queens puts the additional queens on the board to calibrate the software)

On the bottom left you can choose the connection out of 3 different types:
1. USB
2. BT (=Bluetooth classic)
3. BLE (Bluetooth Low Energy)

When changing the connection type, you must "Switch Off" and then switch on the module again by touching it to apply this change.
The BLE connection type is required if you want to connect with an iPhone or Android phone.

# Software Compatibility

<h2>iOS</h2>

<b>Set "Emulation" to "Millennium/Chesslink" and "Connection" to "BLE"!</b>
<table>
  <tr>
    <th>App</th>
    <th>Working?</th>
    <th>Remarks</th>
  </tr>
   <tr>
    <th>ChessLink</th>
    <th>NO</th>
    <th>LEDs are very delayed, which makes this app very much useless in combination with the module</th>
   </tr>
   <tr>
    <th>Hiarcs</th>
    <th>YES</th>
    <th>-</th>
   </tr>
  <tr>
    <th>White Pawn</th>
    <th>YES</th>
    <th>-</th>
   </tr>
</table>

<h2>Android</h2>

<b>Set "Emulation" to "Millennium/Chesslink" and "Connection" to "BLE"!</b>
<table>
  <tr>
    <th>App</th>
    <th>Working?</th>
    <th>Remarks</th>
  </tr>
   <tr>
    <th>Chess.com</th>
    <th>NO</th>
    <th>Connection to board cannot be established</th>
   </tr>
   <tr>
    <th>Chess Dojo</th>
    <th>YES</th>
    <th>-</th>
   </tr>
   <tr>
    <th>Chess for Android</th>
    <th>YES</th>
    <th>-</th>
   </tr>
   <tr>
    <th>ChessLink</th>
    <th>NO</th>
    <th>LEDs are very delayed, which makes this app very much useless in combination with the module</th>
   </tr>
   <tr>
    <th>Chess PGN Master</th>
    <th>YES</th>
    <th>-</th>
   </tr>
  <tr>
    <th>White Pawn</th>
    <th>YES</th>
    <th>-</th>
   </tr>
</table>

<h2>Windows 10</h2>

<table>
  <tr>
    <th>App</th>
    <th>USB</th>
    <th>Bluetooth (Classic)</th>
    <th>Bluetooth Low Energy (BLE)</th>
    <th>Remarks</th>
  </tr>
  <tr>
    <th>BearChess</th>
    <th>YES</th>
    <th>YES</th>
    <th>NO</th>
    <th>the latest versions don't work for me. Version 0.5.9.0 works for me.</th>
  </tr>
  <tr>
    <th>Certabo 4.1 BT</th>
    <th>YES</th>
    <th>YES</th>
    <th>NO</th>
    <th>-</th>
  </tr>
  <tr>
    <th>Lucas Chess R 1.30d</th>
    <th>YES</th>
    <th>NO</th>
    <th>?</th>
    <th>Working with Grahams DLL for Millennium. Version 2.5.2 of Graham's DLL for Millennium seems to work better.</th>
  </tr>
  <tr>
    <th>CB-Emu and Arena</th>
    <th>YES</th>
    <th>NO</th>
    <th>?</th>
    <th>Working with Grahams DLL for Millennium. Version 2.5.2 of Graham's DLL for Millennium seems to work better.</th>
  </tr>
</table>

**To get the USB-connection to the module working, a [USB driver](https://github.com/Chesstimation/OpenMephisto/wiki/USB-Driver) is required**

# Updating the Firmware

## Prerequisites

* Software to flash the firmware to the module:
[ESP-Flasher](https://github.com/Jason2866/ESP_Flasher/releases) (select the appropriate version for your computer)
* Installed USB Driver for CH340 chip (see [USB-Driver](https://github.com/Chesstimation/OpenMephisto/wiki/USB-Driver))
* USB Cable to connect the module to your computer

## Process
* connect the module to your computer using the USB cable. (It is recommended to remove the module from your Mephisto board before flashing the module.)
* Start the ESP-Flasher software
* under "Serial port" you should see the port to which the Open Mephisto module is connected. Select this serial port.
* Then under "Firmware" you need to locate the appropriate firmware for the module, e.g. "20220306-OpenMephisto-LolinD32-PicoTFT.bin"
* finally click "Flash ESP" and the process to update the software is started. This will take approx. 1 minute.
