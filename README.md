# Introduction
The __X68000 Combo Card__ combines the __Midiori__ MIDI Interface Card and the __GALSPanic__ X68000 RAM Expansion Card on a single PCB. This way, both extensions can be built with less effort and one X68000 expansion slot stays available for other cards.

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
| C24-C29 | 6   | SMD Ceramic Capacitor 100nF, 16V (0603) |                     |                      |
| C30     | 1   | Electrolytic Cap 220uF, 16V             | REF0611221M016K     | 581-REF0611221M016K  |
| JP1-JP4 | 4   | Pin-Header 3-pole, 2.54mm               |                     |                      |

# Build Instructions
TBD

## Ordering the PCB
TBD

## Programming the SPI Flash
TBD

## Programming the PLD
TBD

# License
The __X68000 Combo Card__ is released under the MIT License and based on the following work:

* the __Midiori__ MIDI Interface Card, released under CC0 license, Copyright (c) Thomas Daede (tdaede)
* the __GALSPanic__ X68000 RAM Expansion Card, released under the MIT License, Copyright (c) 2020 stas2k

Please refer to the LICENSE file for more information.

# Changelog
v1.0, 06.01.2026: Initial version, based on midiori v2.2 and GALSPanic v2.0
