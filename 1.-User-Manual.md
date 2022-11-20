# Getting started

## Installing the module into the chessboard

**Before you use the Chesstimation Module you need to remove all other modules from your board (with the exception of blank modules). Also any external power supply or optional internal board batteries need to be removed!**

The Chesstimation Module brings its own power supply! It will run in all kinds of different boards, Modular, Exclusive, München. If the board is using an internal voltage of 5V or 6V or even any other voltage does not matter! **Just don't use an external power supply!**

Before installing the Chesstimation Module into the board, it is recommended to switch it off completely (move small slide switch at the bottom side of the module to the left/away from the USB-C connector), then insert the module.

## Switching off and on

### Switch off to standby

The usual procedure to switch off the module is to go into the **Settings** screen and then pressing **Switch Off**. This will also save and apply all changes in the settings and also save the position of the pieces on the board.

You can then simply switch on the module again by tapping somewhere onto the screen.

### Switch off completely

To save battery power (e.g. when not using the module for >3 days), it is recommended to switch off the module completely using the small slide switch located at the bottom side of the module. The switch position to the left/away from the USB connector means **OFF** while to the right/towards the USB connector means **ON**. **ON** is also required if you want to charge the battery while a USB cable is connected.

Please switch off to standby first and then use the slide switch to ensure that your settings and position are saved.

## Starting a new game

To start a new game, place all pieces onto the correct squares, then check if the displayed position on the module's display in correct. If not, go into the **Settings** screen and press **New Game**, then press **Back**.

# Main Screen

On the main screen you see the chessboard to the left.
On the top right you see the battery status and below the "Chesstimation" text you see a Bluetooth symbol when Bluetooth or Bluetooth LE is used or a USB symbol when the USB connection is used.

![](https://github.com/Chesstimation/OpenMephisto/blob/main/images/main-screen.jpg)

When you remove a piece from the board, you will see one character for each removed piece in the right section of the display. All pieces are represented here with their FEN character (Uppercase=White, Lowercase=Black, P=Pawn, R=Rook, N=Knight, B=Bishop, K=King, Q=Queen).

When putting back a piece to the board, always the last character displayed to the right will be used as piece.

With this in mind, you will be soon able to fix even complicate position errors (e.g. after you accidentally hit away a larger amount of pieces from your board) and be able to continue your game! 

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

# Charging the internal battery

To charge the internal battery you should use a 5V power supply and a cable which has a USB-C connector on the module's side. The slide switch needs to be in the **ON** position. Switching off to standby will reduce the needed charging time. 

A full charge needs approx. 4 hours. The fully charged battery will last at least 7 hours playing with full brightness. 

The battery charge indicator in the display is not very much precise, but until the display is showing obvious artefacts, it is still safe to play. While playing you could also safely connect the USB cable to charge the module.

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

<h2>Windows 7/10/11</h2>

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
* under "Serial port" you should see the port to which the Chesstimation module is connected. Select this serial port.
* Then under "Firmware" you need to locate the appropriate firmware for the module, e.g. "20220306-OpenMephisto-LolinD32-PicoTFT.bin"
* finally click "Flash ESP" and the process to update the software is started. This will take approx. 1 minute.
