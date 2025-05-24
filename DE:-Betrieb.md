## Betrieb

Beim Einschalten oder nach dem Drücken der Reset-Taste überprüft der Tester zunächst, ob die DIP-Schalter in einer gültigen Position sind. Ist dies nicht der Fall, wird dies durch kontinuierliches rotes Blinken signalisiert.

Anschließend wird ein Masse-Kurzschluss-Test durchgeführt. Jeder Pin wird daraufhin geprüft, ob er einen Kurzschluss zu GND hat. Wird ein Kurzschluss festgestellt, blinkt die LED 4-mal rot, gefolgt von n grünen Blinks, wobei n den fehlerhaften Pin anzeigt. Es wird nur der erste fehlerhafte Pin gemeldet (beginnend bei Pin 1 gegen den Uhrzeigersinn), auch wenn es mehrere Kurzschlüsse geben kann.

Nach diesen Tests wird der DRAM-Chip initialisiert (die meisten RAMs benötigen 8 RAS-Zyklen).

### Adressdecoder-Test
Die Adressdecoder werden überprüft, um sicherzustellen, dass die ROW- und COLUMN-Adressleitungen korrekt verbunden sind und die Decoder sowie Puffer einwandfrei funktionieren. Hierbei werden zuerst Low-Bytes auf row=0 und col=0 geschrieben. Anschließend werden alle Adressleitungen einzeln durchgegangen und High-Bytes an spezifischen Positionen geschrieben. Dies geschieht sowohl zeilen- als auch spaltenweise. Wenn Adresse 0 überschrieben wird, liegt ein Fehler bei einem Pin vor. Während dieses Tests ermittelt der Tester die physische Größe des Chips und passt sich entsprechend an, um größere oder kleinere Konfigurationen zu unterstützen.

### Zelltest
Jede Zelle wird im Page-Modus adressiert, bei dem eine Zeile gelatcht wird und alle Spalten durchlaufen werden. Verschiedene Bitmuster werden geschrieben, um Fehler und Übersprechen zwischen Zeilen und Spalten zu erkennen. Die folgenden Bitmuster werden getestet:
1. Alle Bits auf '0'.
2. Alle Bits auf '1'.
3. Wechselnde Bits '01...'.
4. Wechselnde Bits '10...'.
5. Pseudo Random Pattern.

### LED-Funktionalität

***Die Bi-Color-LED zeigt die Testergebnisse wie folgt an:***

- **Kontinuierliches Rot - Aus - Rotes Blinken:** Fehler in der DIP-Schalter-Konfiguration oder interner Logikfehler.
- **Stetes Gelb'lich:** Test läuft.
- **1x Rot gefolgt von n grünen Blinks:** Adressleitungsfehler. Die Anzahl der grünen Blinks (n) zeigt die fehlerhafte Adressleitung. Null grüne Blinks entsprechen der Adressleitung 0 (A0).
- **2x Rot gefolgt von n grünen Blinks:** Bit-Testfehler. Die Anzahl der grünen Blinks (n) zeigt das fehlerhafte Muster:
  - Muster 1: Festsitzendes Bit (immer '1').
  - Muster 2: Festsitzendes Bit (immer '0').
  - Muster 3 oder 4: Übersprechen zwischen Spalten.
- **3x Rot gefolgt von n grünen Blinks:** Fehler bei der Datenhaltung während der Refresh-Zyklen. Der RAM hat Daten verloren, bevor die garantierte Refresh-Zeit abgelaufen ist. Refresh-Zeiten sind 2ms für 16/18-Pin-Typen und 4ms für 20-Pin-Typen.
- **4x Rot gefolgt von n grünen Blinks:** Masse-Kurzschluss-Fehler. Die Anzahl der grünen Blinks zeigt den ersten Pin mit Kurzschluss zu GND an.
- **Langes Grün - Kurzes Aus:** Test erfolgreich. Der Tester geht davon aus, dass der Chip ein größerer Typ ist (z. B. 1Mx4, 256x1 oder 64x4).
- **Langes Grün - Kurzes Rot:** Test erfolgreich. Der Tester geht davon aus, dass der Chip ein kleinerer Typ ist (z. B. 256x4, 64x1 oder 16x4). Dies könnte jedoch auf einen Fehler hinweisen (z. B. eine defekte Adressleitung wie A9, wodurch ein 1Mx4 fälschlicherweise als 256x4 erkannt wird). Der Tester kann dies nicht feststellen.
