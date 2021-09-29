# Dumping the NAND flash via RPi GPIO and FT2232H bit-banging

These are the attempts to get a dump of the firmware/software from the nand chip. The nand wasremoved from the PCB and made accessible by soldering a couple of wires to the chip. 2 pieces of software have been used, a heavily modified [c stuff] and a modified (slowed down) [dumpflash]. The resulting file appears to be consistent, but is scrambled, most likely using an LFSR to render the data pseudo random. Attempts to expose the underlying data using naive ways of de-scrambling the data have failed.

# NAND information and hardware setup
The nand chip is the Macronix MX30LF4G28AD ([PDF datasheet](https://www.mxic.com.tw/Lists/Datasheet/Attachments/7805/MX30LF4G28AD,%203V,%204Gb,%20v1.2.pdf)). It was desoldered and glued to a small TSSOP-20 board, then thin wires soldered to the exposed points.

![NAND board](https://github.com/jvandewiel/no-alexa/blob/main/pictures/nand_board.png)

2 attempts to the retrieve the data on the NAND. 

# RPi GPIO
## Setup
The RPi (version B) PGIO pins were connected as below.

![Connections RPi GPIO to NAND](https://github.com/jvandewiel/no-alexa/blob/main/pictures/nand_rpi_pins.svg)

[pic]

## Code

## Results

# FT2232H
## Setup

[pic]
## Code

## Results