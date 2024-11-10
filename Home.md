## Ram-Tester
Ram Tester for vintage CBM Computer RAM Chips (most RAM ever used in C64 / C128 / A-500 & A-2000) - **BETA** do not build/fork yet.

This is a hobbyist project, there is no warranty of any sort and usage is on your own risk. By using any information on this site you agree to this. Please read the license.

I decided to build a tester myself with the aim of being able to test some of the common DRAM chips of the CBM computers 1980-1990.

-> Use the Wiki Navigation on the righthand side. 

## Introduction
This project was started because I had bought a Commodore A2630 card with 2MB Ram at a flea market and wanted to upgrade it with 2MB Ram. On the internet I found either very expensive offers or cheap offers from Chinese dealers. I tried my luck, but of course the card refused to work with the extra RAM at first. So I wanted a test device for the required RAM. On the one hand, there were very simple projects that probably didn't test very well, or semi-professional testers with >1000U$. In the meantime, I was able to sort out the defective RAMs by (accidentally) having a bootable configuration and using the Amiga Test Kit (ATK v1.22) to find out which BITs were faulty and locate possible candidates by checking the schematic.

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)

This Project was/is inspired by:
- Project DRAM (https://github.com/ProjectDRAM/514256B)
- DRAMTESTER (https://github.com/zeus074/dramtester) 
- DRAMARDUINO (https://forum.defence-force.org/viewtopic.php?t=1699)

-> No Code or Schematic was taken from any of those Projects.

So why yet another project? 
1. to have a cheap and simple solution. Not a fancy LCD that offers you no real added value. If a chip is faulty, you probably don't care at which address.
2. have a quick solution. Some other RAM testers take more than 1 minute to test just a 64kb (8kB) chip like the 4164. This project takes less than 3 seconds to test a 256x4 (128kB) chip.
3. simple design with few components - ZIF sockets if you need them often, otherwise normal DIP sockets will probably suffice.
4. small footprint PCB to save costs.
5. have a tester that also supports larger RAMs, such as those used in the Amiga. 

The project should also be able to be built by inexperienced people, so I opted for a solution with ATMEGA 328 processors - known from the Arduino UNO. But just having another shield for the Arduino seemed impractical to me, as you have some limitations due to the Arduino itself (for 20pin ram we really need all available ATMEGA IOs).

The processor can still be programmed and taken over from an [Arduino UNO](https://store.arduino.cc/products/arduino-uno-rev3), programmed with a programmer or programmed via the existing ICSP (e.g. with an AVRISP MKII). If you want to remove the processor for programming, you can swap it between an Arduino UNO and this board. 

Operation is child's play. Plug in the RAM, switch on the power and watch the LED. If it flashes green at the end, everything is OK, if it flashes red, something is broken. 

This tester should work with the following DRAMs (as soon as the software is able to do so): **4164** (64k x 1), **4416** (16k x 4), **4464** (64k x 4), **41256/57** (256k x 1), **514256** (256k x 4) and **514400** (1M x 4). The prerequisite is that GND is on the last pin and VCC on the diagonally opposite pin as well as the IC size of 16, 18 or 20 pins. The currently supported DRAMs and tests carried out can be found in the changelog file.

*->As such, this project will **not** be able to support the following RAM types **2144** (Vcc on pin 18), **6116** (24 pin IC), **4116** (requires negative and 12V voltage).

To keep the build costs low, I have only designed one circuit board. If you want to use the ZIP adapter, you need to cut the PCB along the thick white line. Build cost with PCB actually less than 10U$ if you have the material ready. If you have to order everything, it will be more like 20-30U$.

<img src="https://raw.githubusercontent.com/tops4u/Ram-Tester/refs/heads/main/Schematic/IMG_2988.jpeg" width="400px" align="center"/><br/>
Pre v1.0 PCB build
