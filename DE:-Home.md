## Ram-Tester

Ram Tester für Vintage-CBM-Computer-RAM-Chips (die meisten RAM-Typen, die in C64 / C128 / A-500 & A-2000 verwendet wurden).

Dies ist ein Hobbyprojekt. Es gibt keinerlei Garantie, und die Nutzung erfolgt auf eigenes Risiko. Mit der Nutzung der hier bereitgestellten Informationen stimmst du diesen Bedingungen zu. Bitte lese die Lizenz.

Ich habe diesen Tester entwickelt, um einige der gängigen DRAM-Chips aus CBM-Computern der Jahre 1980 bis 1990 testen zu können.

---

## Einführung

Dieses Projekt entstand, nachdem ich auf einem Flohmarkt eine Commodore A2630-Karte mit 2MB RAM gekauft und auf 4MB erweitern wollte. Im Internet fand ich entweder sehr teure Optionen oder günstige Angebote von chinesischen Händlern. Ich probierte mein Glück, aber wie erwartet verweigerte die Karte mit dem zusätzlichen RAM den Dienst. Deshalb benötigte ich ein Gerät, um den RAM zu testen.

Anfangs stieß ich auf einfache Tester, die wohl nicht zuverlässig waren, oder semi-professionelle Tester, die über 1000 € kosteten. Zwischenzeitlich konnte ich die defekten RAMs identifizieren, indem ich zufällig eine bootfähige Konfiguration fand und mit dem Amiga Test Kit (ATK v1.22) fehlerhafte Bits aufspürte. Mit Hilfe des Schaltplans konnte ich die defekten Chips lokalisieren.

---

### Inspirationsquellen für dieses Projekt:

- [Project DRAM](https://github.com/ProjectDRAM/514256B)
- [DRAMTESTER](https://github.com/zeus074/dramtester)
- [DRAMARDUINO](https://forum.defence-force.org/viewtopic.php?t=1699)

> Hinweis: Keinerlei Code oder Schaltpläne wurden direkt aus diesen Projekten übernommen.

---

### Warum ein neuer RAM-Tester?

1. **Kostengünstig und einfach**: Eine pragmatische Lösung ohne unnötige Extras wie ein LCD. Bei einem defekten Chip ist die genaue Adresse oft irrelevant.
2. **Schnell**: Manche Tester benötigen über eine Minute, um einen kleinen Chip wie den 4164 (8kB) zu testen. Dieses Projekt benötigt weniger als 3 Sekunden für einen 256x4 (128kB) Chip.
3. **Minimalistisches Design**: Wenige Bauteile, optional ZIF-Sockel für häufige Nutzung. Ansonsten reichen normale DIP-Sockel.
4. **Kompakte Platine**: Platzsparendes Design zur Kostenreduzierung.
5. **Unterstützung größerer RAM-Chips**: Auch RAM-Typen, die in Geräten wie dem Amiga verwendet werden, werden unterstützt.

---

### Designentscheidungen

Das Projekt wurde so gestaltet, dass es auch von Anfängern nachgebaut werden kann. Es verwendet den **ATMEGA 328** Prozessor, bekannt vom Arduino UNO. Ich habe mich gegen eine Arduino-Shield-Lösung entschieden, da das Arduino-Design Einschränkungen mit sich bringt (z. B. die Notwendigkeit aller ATMEGA-IOs für 20-poligen RAM).

Der Prozessor kann auf verschiedene Weise programmiert werden:
- Direkt von einem [Arduino UNO](https://store.arduino.cc/products/arduino-uno-rev3).
- Mit einem Programmer oder über die vorhandene ICSP-Schnittstelle (z. B. AVRISP MKII).
- Durch das Austauschen des Prozessors zwischen Arduino UNO und der Tester-Platine.

---

### Bedienung

Die Bedienung ist denkbar einfach:
1. RAM-Chip einstecken.
2. Strom einschalten.
3. LED beobachten:
   - **Grünes Blinken**: Der RAM funktioniert einwandfrei.
   - **Rotes Blinken**: Der RAM ist defekt.

---

### Unterstützte DRAM-Typen

Der Tester ist für die folgenden DRAM-Chips ausgelegt (sofern softwareseitig implementiert):
- **4164** (64k x 1)
- **4416** (16k x 4)
- **4464** (64k x 4)
- **41256/57** (256k x 1)
- **514256** (256k x 4)
- **514258** (256k x 4) Static Column
- **514400** (1M x 4)
- **514402** (1M x 4) Static Column

Voraussetzungen:
- GND auf dem letzten Pin und VCC auf dem diagonal gegenüberliegenden Pin.
- IC-Größe: 16, 18 oder 20 Pins.

Die aktuell unterstützten DRAMs und Tests sind in der Datei `changelog` aufgeführt.

---

### Einschränkungen

Dieses Projekt unterstützt **nicht**:
- **2144**: VCC auf Pin 18.
- **6116**: 24-polige ICs.
- **4116**: Benötigt negative Spannungen und +12V.

---

### PCB-Versionen

Es gibt zwei Platinen-Versionen:
1. **Kompakte SMD-Version**: Etwas kleiner und kostengünstiger.
2. **Through-Hole-Version**: Einfacher für Hobbyisten zu reproduzieren.

Beide Schaltpläne befinden sich im Abschnitt _Schematic_ dieses Repositories.