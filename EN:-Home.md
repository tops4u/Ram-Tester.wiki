## Ram-Tester

Ram Tester for vintage CBM Computer RAM Chips (most RAM commonly used in C64 / C128 / A-500 & A-2000).

This is a hobbyist project. There is no warranty of any kind, and usage is at your own risk. By using any information provided here, you agree to these terms. Please read the license.

I decided to build a tester with the goal of testing some of the common DRAM chips used in CBM computers from 1980 to 1990.

---

## Introduction

This project began after I bought a Commodore A2630 card with 2MB RAM at a flea market and wanted to upgrade it to 4MB. On the internet, I found either very expensive options or cheap offers from Chinese sellers. I tried my luck, but as expected, the card refused to work with the additional RAM. This led me to the need for a device to test the required RAM.

Initially, I encountered simple testers that didn’t seem reliable or semi-professional testers costing over $1000. In the meantime, I managed to identify the faulty RAM by accidentally finding a bootable configuration and using the Amiga Test Kit (ATK v1.22) to detect faulty bits. By checking the schematic, I was able to locate the defective chips.

---

### Inspirations for This Project:

- [Project DRAM](https://github.com/ProjectDRAM/514256B)
- [DRAMTESTER](https://github.com/zeus074/dramtester)
- [DRAMARDUINO](https://forum.defence-force.org/viewtopic.php?t=1699)

> Note: No code or schematic was directly taken from these projects.

---

### Why Create Another RAM Tester?

1. **Affordable and simple**: A no-frills solution without unnecessary features like an LCD. If a chip is faulty, the specific address is often irrelevant.
2. **Fast**: Some testers take over a minute to test a small chip like the 4164 (8kB). This project takes less than 3 seconds for a 256x4 (128kB) chip.
3. **Minimal design**: Few components, with the option for ZIF sockets if needed. Otherwise, standard DIP sockets are sufficient.
4. **Compact PCB**: Designed to minimize footprint and reduce costs.
5. **Support for larger RAM chips**: Includes RAM types used in devices like the Amiga.

---

### Key Design Choices

The project is designed to be easy to build, even for beginners. It uses the **ATMEGA 328** processor, well-known from the Arduino UNO. I avoided creating just another Arduino shield because of the limitations inherent to the Arduino platform (e.g., the need for all available ATMEGA IOs for 20-pin RAM).

The processor can be programmed in multiple ways:
- Directly from an [Arduino UNO](https://store.arduino.cc/products/arduino-uno-rev3).
- Using a programmer or the existing ICSP interface (e.g., AVRISP MKII).
- By swapping the processor between the Arduino UNO and this board.

---

### Operation

Operating the RAM tester is simple:
1. Insert the RAM chip.
2. Turn on the power.
3. Observe the LED:
   - **Green flash**: The RAM is functioning correctly.
   - **Red flash**: The RAM is faulty.

---

### Supported DRAM Types

The tester is designed to support the following DRAM chips (pending software implementation):
- **4164** (64k x 1)
- **4416** (16k x 4)
- **4464** (64k x 4)
- **41256/57** (256k x 1)
- **514256** (256k x 4)
- **514258** (256k x 4) Static Column
- **514400** (1M x 4)
- **514402** (1M x 4) Static Column


Requirements:
- GND on the last pin and VCC on the diagonally opposite pin.
- IC size: 16, 18, or 20 pins.

The changelog file lists currently supported DRAMs and test details.

---

### Limitations

This project will **not** support:
- **2144**: VCC on pin 18.
- **6116**: 24-pin IC.
- **4116**: Requires negative and +12V voltages.

---

### PCB Versions

Two PCB versions are available:
1. **Compact SMD Version**: Slightly smaller and more affordable.
2. **Through-Hole Version**: Easier to reproduce for hobbyists.

Both schematics are available in the _Schematic_ section of this repository.