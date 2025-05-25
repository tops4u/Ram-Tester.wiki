## Umfang

Die Idee hinter diesem Tester war es, eine schnelle und einfache Lösung zu schaffen. Leider wurde im Laufe des Projekts klar, dass die Hardware etwas komplexer wurde, als ursprünglich erwartet. Daher gibt es nun zwei Versionen: eine **SMD-Version** und eine **konventionelle Durchsteck-Version** (Thru-Hole). Beide Designs stehen dir zur Verfügung.

**HINWEIS:** Die folgenden Aspekte werden **nicht** getestet:

1. **Geschwindigkeit und Timing-Anforderungen:**  
   Die Tests sind so ausgelegt, dass sowohl langsame als auch schnelle RAMs den Test bestehen sollten. Der Tester überprüft jedoch nicht, ob 70ns-RAM tatsächlich fehlerfrei bei 70ns arbeitet. Engere Timing-Vorgaben (z. B. Datenverfügbarkeit nach CAS Low, die oft unter 10ns liegt) können mit einem Mikrocontroller wie dem ATMEL 328p, der eine Eingangsverzögerung von 90ns hat, nicht getestet werden. Trotzdem prüft das Gerät die Datenhaltung (Retention-Zeit) – wahrscheinlich der wichtigste Test überhaupt, weil er die Alterung der Kondensatoren in den Speicherzellen zuverlässig aufdeckt.

2. **Spannungspegel:**  
   Der Tester kann keine Spannungspegel überprüfen. Dies liegt daran, dass Vintage-RAM TTL-kompatibel ist, während moderne Technologie (einschließlich des hier verwendeten Mikrocontrollers) auf CMOS-Pegeln basiert. Eine ausführliche Erklärung findest du in den [FAQ](https://e2e.ti.com/support/logic-group/logic/f/logic-forum/862744/faq-what-s-the-difference-between-ttl-and-5v-cmos-logic) von Texas Instruments.

3. **Falsch-positive/-negative Ergebnisse:**  
   Obwohl große Sorgfalt auf Genauigkeit gelegt wurde, gibt es keine 100%ige Garantie, dass der Tester keine falsch-positiven oder falsch-negativen Ergebnisse liefert.

---

### Wichtige Überlegung

Dieses Projekt sollte nicht abgelehnt werden, nur weil die RAMs (noch) nicht so umfassend getestet werden, wie du es dir wünschst (basierend auf den oben genannten Einschränkungen). Tatsächlich testen auch die oben verlinkten Projekte keine dieser Punkte – nicht einmal die Adressleitungskonnektivität. Zum Beispiel könnte ein RAM-Chip mit einem verbogenen Adress-Pin bei anderen Testern als "OK" durchgehen, während dieses Projekt eine gründlichere Prüfung anstrebt.
