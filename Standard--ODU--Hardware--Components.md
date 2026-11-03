Traces are verified for the ODU Board with these Numbers:
- Part Number 1: 2700974 Rev B
- Part Number 2: 2762974
- Part Number 3: 2766974
- Board Version: MAR 2016

## Components
U9 = BCM BCM4515K0LEG<br>
U20 = ALT 10M02SCU169I7G, Configuration-flash-based fabric
- TTL/UART/OTHER(?): FPGA, N10 N11 RX TX pins

U25 = NXP MK64FN1M0VLQ12, Cortex-M4 at 120 MHz, 1 MB flash, 256 kB SRAM, USB, multiple UARTs, Ethernet MAC
- SPI: SPI1 SPI2
- TTL/UART(?): MOT
- I2C: No label, between this chip and BCM

U30 = 3171Z - Renesas ISL3171EIUZ
- Debug transceiver chip.
- Getting to the ISL3171EIUZ part number.
  - 3171Z is marked on the chip, see page 2 for relevance.
  - Chip measures 3mm x 3mm, MSOP/M8.118 measurements, see page 18.
  - The A/B/Z/Y pins are all on the right side of the chip, see page 3.
- RA-RB have a 120Ω resistor (measured without subtracting probes) indicating that the ISL3171EIUZ is configured for RS-422, see page 6.
- Source: https://www.alldatasheet.net/datasheet-pdf/view-marking/1054306/RENESAS/ISL3171EIUZ.html

U32 = NXP LPC2103F, ARM7TDMI-S, only 32 kB flash
- SPI: SPI0, a single pin

#### Sources:<br>
https://www.nxp.com/part/LPC2364FBD100<br>
https://www.nxp.com/docs/en/data-sheet/LPC2364_65_66_67_68.pdf<br>