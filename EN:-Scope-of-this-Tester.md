## Scope

The idea behind this tester was to create a fast and simple solution. However, as the project progressed, it became clear that the hardware became a bit more complex than initially anticipated. As a result, there are now two versions available: a **SMD version** and a **conventional Thru-Hole version**. Both designs are available for you to use.

**NOTE:** The following aspects will **not** be tested:

1. **Speed & Timing Requirements:**  
   The tests are designed in such a way that both slow and fast RAM should pass. However, the tester does not verify whether 70ns RAM actually operates flawlessly at 70ns. Tight timing constraints (e.g., Data Availability after CAS Low, which is often below 10ns) cannot be tested using a microcontroller like the ATMEL 328p, which has an input settling time of 90ns. Still it tests the data retention time - probably one of the most important since it will detect derating of capacitors in memory cells.

2. **Voltage Levels:**  
   The tester cannot verify voltage levels. This is due to vintage RAM being TTL level compliant, while modern technology (including the microcontroller used in this project) operates at CMOS levels. For a detailed explanation, see the Texas Instruments [FAQ](https://e2e.ti.com/support/logic-group/logic/f/logic-forum/862744/faq-what-s-the-difference-between-ttl-and-5v-cmos-logic).

3. **False Positives/Negatives:**  
   While efforts have been made to ensure accuracy, there is no 100% guarantee that the tester will not produce false positives or false negatives.

---

### Important Consideration

Don't dismiss this project just because the RAMs are not (yet) tested as rigorously as you might hope based on the above limitations. In fact, none of the similar projects referenced above test the listed aspects, not even address line connectivity. For example, a RAM chip with a bent address pin might pass as "OK" on other testers, whereas this project aims to provide more thorough testing.
