## Operation

On power-on or after pressing the reset button, the tester first verifies if the DIP switches are in a valid position. If not, it signals an error with continuous red flashing.

Next, a ground-short test is performed. Each pin is checked for shorts to GND. If a short is detected, the LED flashes red 4 times followed by n green flashes, where n indicates the failing pin. Only the first failing pin (starting counter-clockwise from pin 1) is reported, though there may be multiple shorts.

Once the checks are complete, the DRAM chip is initialized (most RAM requires 8 RAS cycles).

### Address Decoder Test
The address decoders are tested to ensure that ROW and COLUMN address lines have proper connections and that the decoders and buffers are functioning. This test writes low bytes to row=0 and col=0, then cycles each address line individually by writing high bytes to specific locations. The process is performed row-wise and column-wise. If address 0 is overwritten, it indicates a failing pin. During this test, the tester determines the physical size of the chip and adjusts accordingly, supporting larger or smaller configurations.

### Cell Test
Each cell is addressed using Page Mode, where one row is latched, and all columns are cycled. Various patterns are written to detect faults and cross-talk between rows and columns. The following bit patterns are tested:
1. All bits set to '0'.
2. All bits set to '1'.
3. Alternating bits '01...'.
4. Alternating bits '10...'.
5. Pseudo Random Patterns

### LED Functionality

***The Bi-Color LED indicates the result of each test:***

- **Continuous Red - Off - Red Flashing:** DIP switch configuration error or internal logic error.
- **Constant Yellow'ish:** Test in progress.
- **1x Red followed by n Green Flashes:** Address line error. The number of green flashes (n) indicates the failing address line. Zero green flashes correspond to address line 0 (A0).
- **2x Red followed by n Green Flashes:** Bit test error. The number of green flashes (n) indicates the failing pattern:
  - Pattern 1: Stuck bit (always '1').
  - Pattern 2: Stuck bit (always '0').
  - Pattern 3 or 4: Crosstalk between columns.
- **3x Red followed by n Green Flashes:** Data retention error during refresh cycles. RAM lost data below the guaranteed refresh time. Refresh times are 2ms for 16/18-pin types and 4ms for 20-pin types.
- **4x Red followed by n Green Flashes:** Ground short error. The number of green flashes indicates the first pin shorted to GND.
- **Long Green - Short Off:** Test successful. The tester assumes the chip is a larger type (e.g., 1Mx4, 256x1, or 64x4).
- **Long Green - Short Red:** Test successful. The tester assumes the chip is a smaller type (e.g., 256x4, 64x1, or 16x4). However, this may indicate a fault (e.g., a faulty address line like A9 causing a 1Mx4 to be misidentified as 256x4). The tester cannot determine this.
