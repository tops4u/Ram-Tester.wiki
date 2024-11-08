## Ram-Tester
Ram Tester for vintage CBM Computer RAM Chips (most RAM ever used in C64 / C128 / A-500 & A-2000) - **BETA** do not build/fork yet.

This is a hobbyist project, there is no warranty of any sort and usage is on your own risk. By using any information on this site you agree to this. Please read the license.

I decided to build a tester myself with the aim of being able to test some of the common DRAM chips of the CBM computers 1980-1990.

-> Use the Wiki Navigation on the righthand side. 

## Introduction
This project was started because I had bought a Commodore A2630 card with 2MB Ram at a flea market and wanted to upgrade it with 2MB Ram. On the internet I found either very expensive offers or cheap ones from Chinese dealers. I tried my luck, but of course the card initially refused to work with the additional RAM. So I wanted a tester for the required RAM. On the one hand, there were very simple projects, which probably didn't test very well, or semi-professional testers with >1000U$. Meanwhile I was able to sort the defect RAM out by having (by chance) a bootable Configuration and using Amiga Test Kit (ATK v1.22) to figure out which BIT are faulty and pinpoint possible candidates by checking the schematic. 

This Project was/is inspired by:
- Project DRAM (https://github.com/ProjectDRAM/514256B)
- DRAMTESTER (https://github.com/zeus074/dramtester) 
- DRAMARDUINO (https://forum.defence-force.org/viewtopic.php?t=1699)

-> No Code or Schematic was taken from any of those Projects.

So why yet another Project? 
1. Have a cheap and simple solution. No fancy LCD that does not give you real added value. If a chip is faulty you probably don't care at which address.
2. Have a fast solution. Some other RAM Testers take more than 1 minute to just test a 64kb (8kB) Chip like the 4164. This project takes less than 3 secs for a 256x4 (128kB) Chip to test.
3. Easy Setup with few components - ZIF Sockets if you need it often, otherwise probably normal DIP Sockets will be ok.
4. Small Footprint PCB to save cost.
5. Have a Tester that also supports larger RAM used in Amiga for example. 

The project should also be able to be built by inexperienced people, which is why I decided on a solution with ATMEGA 328 processors - known from the Arduino UNO. But just having another Shield for Arduino seemed unpractical since you have some limitations by the Arduino itself (for 20Pin Ram we just really need all the ATMEGA IOs available).

The processor can still be programmed and taken from an [Arduino UNO](https://store.arduino.cc/products/arduino-uno-rev3), programmed with a programmer or programmed via the existing ICSP (e.g. with an AVRISP MKII). People who want to remove the processor for programming can swap it between an Arduino UNO and this Board. 

Operation is child's play. Insert the RAM, switch on the power and observe the LED. if it flashes green at the end, everything is ok, if it flashes red, something is broken. 

This Tester should work with the following DRAM (as soon as the software is able to do so): **4164** (64k x 1), **4416** (16k x 4), **4464** (64k x 4), **41256/57** (256k x 1), **514256** (256k x 4) and **514400** (1M x 4). The prerequisite is that GND is on the last pin and VCC on the diagonally opposite pin as well as the IC size of 16, 18 or 20 pins. Check the changelog File for current supported DRAMs and performed Tests.

*->As such, this Project will **not** be able to support the following RAM Types **2144** (Vcc on Pin 18), **6116** (24 Pin IC), **4116** (needs negative and 12V Voltage).*

In order to keep build cost low, I just designed one PCB. If you want to use the ZIP Adapter you need to cut the PCB along the thick white line. Build cost with PCB actually less than 10U$ if you have the Material ready. If you need to order everything it is more likely to be 20-30U$.

<img src="https://raw.githubusercontent.com/tops4u/Ram-Tester/refs/heads/main/Schematic/IMG_2988.jpeg" width="400px" align="center"/><br/>
Pre v1.0 PCB build
