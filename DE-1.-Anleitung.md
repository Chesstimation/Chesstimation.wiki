# Vorbereitungen

## Das Modul im Schachbrett installieren

**Bevor das Chesstimation-Modul in einem Modular, Exclusive oder München Brett eingeschoben wird, müssen alle anderen Module (außer Leermodule) entfernt werden! Auch eine externe Stromversorgung und eventuell vorhandene interne Batterien müssen entfernt werden.**  

Das Chesstimation-Modul bringt eine eigene Stromversorgung über einen LiPo-Akku bzw. über den USB-C Anschluss mit. Daher ist es egal, mit welcher Spannung das Original-Brett betrieben wird. Das Modul funktioniert sowohl in 5V als auch in 6V Brettern. **Auf keinen Fall jedoch eine externe Stromversorgung anschließen!**

Bevor das Modul eingeschoben wird, sollte man es mit dem kleinen Schiebeschalter an der Unterseite ausschalten (nach links / vom USB-C Anschluss weg ist AUS).

## Ein- und Ausschalten

### Ausschalten in den Standby

Um das Modul auszuschalten sollte man folgendermaßen vorgehen: In die **Settings** gehen, dann auf **Switch Off**. Dadurch werden auch alle Einstellungen und die Stellung auf dem Brett gespeichert.

Einschalten kann man das Board dann wieder durch ein einfaches Tippen auf den Touchscreen.

### Komplettes Ausschalten

Bei Spielunterbrechungen von mehr als 1 Tag sollte man das Modul komplett ausschalten, um Akku zu sparen. Dazu schiebt man den kleinen Schiebeschalter an der Unterseite des Moduls nach links / vom USB-C Anschluss weg. Das ist **AUS**. Nach rechts / zum USB-C Anschluss hin ist **AN**. **AN** muss auch gewählt werden, um den eingebauten Akku des Moduls über USB zu laden.

Bitte erst in den Standby schalten, bevor man das Modul mit dem Schiebeschalter ausschaltet. Somit wird gewährleistet, dass die Einstellungen gespeichert werden.

## Ein neues Spiel starten

Um ein neues Spiel zu beginnen, platzieren Sie alle Figuren auf den richtigen Feldern und überprüfen Sie dann, ob die angezeigte Position auf dem Display des Moduls korrekt ist. Wenn nicht, gehen Sie zum Bildschirm **Settings** und drücken Sie **New Game** und dann **Back**.

# Hauptbildschirm

Auf dem Hauptbildschirm sehen Sie das Schachbrett auf der linken Seite.
Oben rechts sehen Sie den Batteriestatus und unter dem Text "Chesstimation" sehen Sie ein Bluetooth-Symbol, wenn Bluetooth oder Bluetooth LE verwendet wird, oder ein USB-Symbol, wenn die USB-Verbindung verwendet wird.

![](https://github.com/Chesstimation/OpenMephisto/blob/main/images/main-screen.jpg)

Wenn man eine Figur vom Brett nimmt, erscheint für jede Figur ein Buchstabe im rechten Teil des Bildschirms. Diese Buchstaben entsprechen der FEN-Notation. (Großbuchstabe=Weiß, Kleinbuchstabe=Schwarz, P=Bauer(Pawn), R=Turm(Rook), N=Springer(Knight), B=Läufer(Bishop), K=König, Q=Dame(Queen))

Wenn dann eine Figur zurück auf das Brett gestellt wird, entspricht diese Figur der letzten in der Buchstabenreihe stehenden Figur.

Wenn man daran denkt, kann man mit ein wenig Übung auch durcheinander gekommene Stellungen wieder korrigieren. (Selbst wenn man aus Versehen das ganze Brett umgeworfen hat, kann man so die Figuren wieder in der richtigen Reihenfolge aufstellen.) 

# Settings Bildschirm

![](https://github.com/Chesstimation/OpenMephisto/blob/main/images/settings-screen.jpg)

Durch Drücken auf **Settings** auf dem Hauptbildschirm, kommt man in das Settings Menü.

Oben links im Settings Menü kann man zwischen zwei verschiedenen Schachbrett-Emulationen wählen:

1. Millennium/Chesslink
2. Certabo (w Queens stellt die beiden zusätzlichen Kalibrierdamen auf das Schachbrett)

Unten links kann man wählen, wie das Modul mit dem Computer / Smartphone kommuniziert:
1. USB
2. BT (=klassisches Bluetooth)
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
    <th>JA</th>
    <th>JA</th>
    <th>NEIN</th>
    <th>Unter den Programmeinstellungen muss man einen Parameter hinzufügen: Rechtklick auf das Icon, "Eigenschaften" und dann bei Ziel am Ende "--port-not-strict" hinzufügen, in etwa so: "C:\Program Files (x86)\Certabo_4.1_BT_64bit\main.exe" --port-not-strict</th>
  </tr>
  <tr>
    <th>Lucas Chess R 2.06b</th>
    <th>JA</th>
    <th>JA</th>
    <th>?</th>
    <th>Funktioniert bei mir über USB und Bluetooth Classic mit Grahams Certabo DLL (Version 3.6.3). Mit der aktuellen DLL für Millennium (Version 4.8.4) funktioniert es nur über USB, nicht mit Bluetooth.</th>
  </tr>
  <tr>
    <th>CB-Emu and Arena</th>
    <th>JA</th>
    <th>JA</th>
    <th>?</th>
    <th>Funktioniert bei mir über USB und Bluetooth Classic mit Grahams Certabo DLL (Version 3.6.3). Mit der aktuellen DLL für Millennium (Version 4.8.4) funktioniert es nur über USB, nicht mit Bluetooth.</th>
  </tr>
</table>

**To get the USB-connection to the module working, a [USB driver](https://github.com/Chesstimation/OpenMephisto/wiki/USB-Driver) is required**

# Die Firmware aktualisieren

## Voraussetzungen

* Software zum Laden der Firmware auf das Modul:
[ESP-Flasher](https://github.com/Jason2866/ESP_Flasher/releases) (die entsprechende Version für deinen Computer auswählen)
* ein USB Treiber für den CH340 Chip muss installiert sein (siehe [USB-Driver](https://github.com/Chesstimation/OpenMephisto/wiki/USB-Driver))
* ein USB-Kabel um das Modul mit dem Computer zu verbinden

## Vorgehensweise
* Verbinde das Modul mit dem Computer über ein USB-Kabel. (Am besten das Modul vor dem Flashen aus dem Schachbrett herausziehen.)
* Die ESP-Flasher Software starten.
* Unter "Serial port" muss der Port ausgewählt werden über den das Modul mit dem USB-Anschluss verbunden ist.
* Dann unter "Firmware" die entsprechende bin-Datei mit der aktuellen Firmware auswählen, z.B. "20230320-chesstimation141.bin"
* Schließlich "Flash ESP" klicken und der Prozess startet. Dies dauert etwa eine Minute. Den Prozess auf keinen Fall unterbrechen.
