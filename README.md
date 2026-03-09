# Introduction
The __X68000 Combo Card__ combines the __Midiori__ MIDI Interface Card and the __GALSPanic__ X68000 RAM Expansion Card on a single PCB. This way, both extensions can be built with less effort and one X68000 expansion slot stays available for other cards.

<img src="x68k_combocard_rev1.jpg" alt="x68k_combocard_rev1" height="400">

Important notice: The Sharp X68000 does not automatically detect the available RAM. Boot into Human68k and use SWITCH.X to configure the amount of RAM installed in your machine. After a restart, the expanded memory should then be shown by LHES or memory test programs such as memtest68k. There is nothing to configure for the MIDI interface, just start playing your favourite games that support MIDI music.

For Midiori- or GALSPanic-specific documentation, manuals and compatibility lists, please refer to the respective github-pages.

https://github.com/tdaede/midiori

https://github.com/stas2k/galspanic

# BOM
The following table provides a BOM and Mouser part numbers for the two main parts of the circuit. It is possible to populate the Combo Card only for use as MIDI interface or only for use as memory expansion.

MIDI interface:
| Part    | Pcs | Type / Value                            | Part Number         | Mouser PN            |
|---------|:---:|-----------------------------------------|---------------------|----------------------|
| J2      | 1   | Pin-Header, 1.27mm                      | 20021121-00010T4LF  | 649-221121-00010T4LF |
| J3      | 1   | 5-pin Mini-DIN Jack                     | MD-50SM             | 490-MD-50SM          |
| U1      | 1   | Low-Voltage CMOS Hex Buffer             | MC74LCX07DR2G       | 863-MC74LCX07DR2G    |
| U2      | 1   | SPI Flash                               | AT25SF081B-SSHB-T   | 724-AT25SF081BSSHBT  |
| U3      | 1   | LDO Voltage Regulator 1.2V              | TLV73312PDBVR       | 595-TLV73312PDBVR    |
| U4-U9   | 6   | 8-Bit Dual-Supply Bus Transceiver       | SN74LVC8T245DWR     | 595-SN74LVC8T245DWR  |
| U10     | 1   | Lattice FPGA ICE40HX                    | ICE40HX1K-VQ100     | 842-ICE40HX1K-VQ100  |
| U11     | 1   | LDO Voltage Regulator 3.3V              | TLV73333PDBVR       | 595-TLV73333PDBVR    |
| X1      | 1   | Oscillator 16.0MHz                      | CB3LV-5I-16M000000  | 774-CB3LV-5I-16M0000 |
| C1, C2  | 2   | SMD Ceramic Capacitor 4.7uF, 16V (0805) | CL21A475KOFNNNE     | 187-CL21A475KOFNNNE  |
| C3-C23  | 21  | SMD Ceramic Capacitor 100nF, 16V (0805) | C0805C104M4RACTU    | 80-C0805C104M4R      |
| R1      | 1   | SMD Resistor 10k (0805)                 |                     |                      |
| R2, R3  | 2   | SMD Resistor 220R (0805)                |                     |                      |
| R4, R5  | 2   | SMD Resistor 0R (0805)                  |                     |                      |

Memory expansion:
| Part    | Pcs | Type / Value                            | Part Number         | Mouser PN            |
|---------|:---:|-----------------------------------------|---------------------|----------------------|
| U13-U17 | 5   | 16Mb 1M x16 Low Power SRAM (2MB)        | CY62167ELL-45ZXI    | 727-CY62167ELL-45ZXI |
| U12     | 1   | Atmel ATF22V10C PLD                     | ATF22V10C-10XU      | 556-ATF22V10C-10XU   |
| C24-C29 | 6   | SMD Ceramic Capacitor 100nF, 16V (0805) | C0805C104M4RACTU    | 80-C0805C104M4R      |
| C30     | 1   | Electrolytic Cap 220uF, 16V             | REF0611221M016K     | 581-REF0611221M016K  |
| JP1-JP4 | 4   | Pin-Header 3-pole, 2.54mm               |                     |                      |

# Build Instructions

## Ordering the PCB
The PCB can be ordered at any PCB manufacturer, such as JLCPCB or PCBWay. In the [fab/](fab/) directory, there is a ZIP file with the Gerber and drill files, that can be used as-is to upload it to the manufacturer.

For most manufacturers, you can likely leave all order options with their default values. I did not bother going for ENIG Gold plating and gold plated fingers and chose the cheaper, leaded HASL option instead. If you plan to solder your board in a reflow-process, it is advisable to add a stencil for the TOP layer to your order.

If the manufacturer of your choice supports chamfered board edges for the contacts, it is advisable to choose that option. Alternatively the board edges can also be carefully sanded down manually, to make the insertion into the X68000 expansion slots easier.

## Programming the SPI Flash (Midi interface)
The AT25SF08 SPI Flash holds the bitstream for the FPGA. On power-up, the FPGA pulls the bitstream via SPI from the flash chip automatically, so there is no need to program the FPGA itself. Prior to being soldered to the PCB, the AT25SF08 SPI Flash can be programmed using either:
* XGecu T48 (TL866II-3G) Universal Programmer (recommended, easier way)
* Any SPI flash toolchain, for example _flashrom_, with any supported FTDI USB-SPI chipset (e.g. FT2232H)

The compiled bitstream of the Midiori project can be found in the [gateware/](gateware/) directory and can be programmed using one of the above-mentioned ways as-is.

The 10-pin header on the board also allows for later In-Circuit connection to the SPI flash.

## Programming the PLD (RAM expansion)
The Programmable Logic Device (PLD) ATF22V10 is responsible for controlling the enable lines to the five SRAM chips based on the jumper JP1-JP4 settings, the address lines A21 to A23 and the X68000's Address Strobe (/AS) signal. It will also control the Data Transfer Acknowledge (DTACK) signal and pull it low once the memory has completed the data transfer.

The PLD can be programmed prior to soldering with the XGecu T48 (TL866II-3G) Universal Programmer. The *.pld source file and the compiled *.jed file can be found in the [pld/](pld/) directory. If you want to compile your own *.jed file, please note that the syntax of the *.pld file is written for the GALasm compiler (https://github.com/daveho/GALasm) and won't work with programs like WinCUPL.

While programming the PLD, I did not bother to set the fuse bit or to use the "Encrypt chip" feature of the XGecu T48 programmer. This way, the chip can be easily verified against the *.jed file after programming.

## 3D-printed Parts
There are *.stl files available in the [models/](models/) directory to print a fitting slot cover for the X68000 and to print two ejection levers.

<img src="models/x68k_combocard_slotcover/x68k_combocard_slotcover.png" alt="x68k_pull" height="200">
<img src="models/x68k_pull/x68k_pull.png" alt="x68k_combocard_slotcover" height="200">

## Mini-DIN Adapter
The MIDI output uses a 5-pole Mini-DIN socket, to not exceed the height of a single expansion slot. This requires either building a Mini-DIN to DIN adapter, or to directly build a Mini-DIN to DIN MIDI cable. The pinout of the Mini-DIN socket follows the standard MIDI pinout:<br>
1 - N/C<br>
2 - GND<br>
3 - N/C<br>
4 - 5V Ref<br>
5 - MIDI Out

# Changelog
**v1.1, 09.03.2026:** Fixed routing of U12, removed MSK jumper completely, updated *.pld and *.jed files for U12, harmonized cap footprints to all 0805

**v1.0, 06.01.2026:** Initial version, based on midiori v2.2 and GALSPanic v2.0. This version needs to have the 10MB and MSK jumpers (JP4, JP5) removed and pin 23 of U12 patched to pin 1 in order for the memory expansion to work. It is recommended to build v1.1 instead.

# License
The __X68000 Combo Card__ is released under the MIT License and based on the following work:

* the __Midiori__ MIDI Interface Card, released under CC0 license, Copyright (c) Thomas Daede (tdaede)
* the __GALSPanic__ X68000 RAM Expansion Card, released under the MIT License, Copyright (c) 2020 stas2k

Please refer to the [LICENSE](./LICENSE) file for more information.

