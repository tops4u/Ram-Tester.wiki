## Scope
The idea of this tester was a fast and simple solution. Sadly as the project progressed it became clear that the HW got a bit more complex than initialy anticipated. So there is now a SMD Version and a conventional Thru-Hole version. Both Desigins can be used by you. 

**NOTE:** The following will <INS>not</INS> be tested:
1. Speed & timing requirements. The tests are carried out in a way that slow and fast RAM should pass. It will not test if 70ns RAM really works flawless at 70ns.
2. Pin connectivity, buffers and decoders are only simply checked if they work - no checks for severe internal errors or crosstalk. As such it is tested that no Pin got disconnected or the Buffer/Decoder ignores this pin. If the Decoder or Buffer confuses Pins this might go unnoticed.
3. Voltage Levels can not be checked. This is due to the fact that vintage RAM is TTL Level compliant, while current technology is usually CMOS (like the µC used in this Project the ATMEL 328p). For an explanation check for example the Texas Instruments site [Link](https://e2e.ti.com/support/logic-group/logic/f/logic-forum/862744/faq-what-s-the-difference-between-ttl-and-5v-cmos-logic)
4. Of course there is no 100% Warranty that the Tester will not render false positive or false negative test Results. 

=> Don't let the project down because the RAMs might not (yet) be as thoroughly tested as you might wish (after having seen the list above). None of the linked Projects above test any of those points, not even address line connectivity. So most probably a working chip with a bent up address pin would pass as "OK" on the other RAM Testers. 

