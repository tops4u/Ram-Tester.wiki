
## Operation
On Power on or after pressing the Reset Button it first checks if the DIP Switches are in a valid position. If this is not the case it will signal it with continuous red flashing.
The a Groung-Short test is performed. Each pin is tested if it has a short to GND. If this is the case the LED will flash 4 times red and n times green to indicate the failing pin. Only the first pin (starting with pin 1 counter clock wise) is reported. There may be multiple GND shorts.

Then the DRAM Chip is properly initialized (most RAM require 8-RAS cycles). 

First the address decoders are tested. ROW and COLUMNS are tested on each single address line if the pin actually has connection, address decoders and buffers are working. This test will first write all low bytes to row=0 and col=0. Then it cycles each address line one-by-one and writes high bytes to this location. This is done row wise and column wise. If address 0 is overwritten then on pin failed to properly work. During this test the Tester tries to figure out the current size for the given physical size of the chip. Each config allows larger and smaller RAM.

Now the cell test starts. Each cell is addressed by using Page Mode (Latch one row and cycle through all columns). Various patterns are written in order to check different faults. Crosstalk checks are performed to check if bits have any influence on neighbouring bits (row or columns wise). 

The following bit patterns are used:  
1. Pass = All Bit set to '0'.
2. Pass = All Bit set to '1'.
3. Pass = Bits set to '01'...
4. Pass = Bits set to '10'...

## LED Function:
***The result of each test is announced by the Bi-Color LED.***
- Continuous Red - Off - Red Flashing: Config Error with the DIP Switches or internal Logic Error
- Constant Green or Green fading to Yellow(ish) : Test ongoing
- 1x Red followed by n Green Flashes : Addressline Error. n-Green indicates the failing Addressline - Keep in mind zero green blink will be issued for address line 0 (A0)
- 2x Red followed by n Green Flashes : Error during Bit Testing. n-Green indicates the failing Pattern. (Pattern 1 - Stuck Bit in On, Pattern 2 - Stuck Bit in Off, 3 or 4 there is crosstalk between columns).
- 3x Red followed by n Green Flashes : Error in Data Retention (Refresh Cycle). The Ram lost content below the guaranteed Refresh Time. For 16 and 18 Pin Types the Test uses 2ms for 20 Pin 4ms Refresh Time. 
- 4x Red followed by n Green Flashes : Ground short error. The first pin that actually shorts to ground is indicated by the amount of green blinks. 
- Long Green - short off  : Test successful. The Tester assumed this to be the larger Type to Test (1Mx4, 256x1 or 64x4)
- Long Green - short red  : Test successful. The Tester assumed this to be the smaller Type to Test (256x4, 64x1 or 16x4) **BUT**: If the Chip is not this type, this could mean a faulty Adressline (like A9 for 1Mx4 therefore it will be mistakenly accounted as 256x4 - the tester has no way to figure this out). 

