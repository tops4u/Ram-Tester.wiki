## Überprüfung nach dem Zusammenbau

Nach dem Zusammenbau kannst du überprüfen, ob alles korrekt funktioniert. Beim ersten Start oder nach einer neuen Firmware-Installation wird der EEPROM auf die Standardwerte zurückgesetzt – dies hängt vom verwendeten Programmierer ab. In der Regel setzt die Arduino-IDE den EEPROM auf Standard zurück.

---

### So deaktivierst du den Testmodus

Um den Testmodus zu deaktivieren:
1. Stelle alle DIP-Schalter auf **ON**.
2. Setze die Platine zurück.
3. Stelle alle DIP-Schalter auf **OFF**.
4. Setze die Platine erneut zurück.

Der Testmodus bleibt deaktiviert, bis die nächste Firmware hochgeladen wird.

---

### So erkennst du, ob der Testmodus aktiv ist

Wenn der Testmodus aktiv ist:
- Die LED leuchtet zunächst **grün**, dann **rot**, und bleibt schließlich konstant **grün**.

---

### Wie der Testmodus funktioniert

1. Nimm ein Drahtstück mit einer Mindestlänge von 10cm.
2. Verbinde den Draht mit dem letzten Pin des ZIF-Sockels (rechts oben, wenn die Platine so ausgerichtet ist, dass der Text lesbar ist).
3. Stelle sicher, dass **alle DIP-Schalter auf OFF** stehen.

Verwende den Draht, um jeden Kontakt auf den ZIP- und ZIF-Sockeln zu prüfen:
- Wenn ein Pin berührt wird, sollte die **rote LED** leuchten (die LED wird dadurch gelblich, da die grüne LED weiterhin leuchtet).
- **Ausnahmen:**
  - **Pin 15 des ZIF-Sockels** und **Pin 20 des ZIP-Sockels** (der ganz rechte Pin): Die LED wird ausgeschaltet.
  - **Pin 5 des ZIP-Sockels** ist Masse, sodass keine Änderung bei der LED auftritt.

Für alle anderen Pins sollte die **rote LED** leuchten, während die grüne LED an bleibt. Falls dies nicht der Fall ist, überprüfe deine Lötstellen.

---

### Deaktivieren des Testmodus

Siehe oben, wie der Testmodus deaktiviert werden kann.

---

### Video zum Testmodus

Eine Demonstration des Testmodus findest du im [YouTube-Video](https://youtu.be/t8-MixAbiWc).
