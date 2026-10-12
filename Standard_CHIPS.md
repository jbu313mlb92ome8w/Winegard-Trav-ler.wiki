# Traces are verified for the ODU Board with these Numbers:
- Part Number 1: 2700974 Rev B
- Part Number 2: 2762974
- Part Number 3: 2766974
- Board Version: MAR 2016

## IDU
U100 = TI SN65176B, RS-485 Differential Bus Transceiver<br>
U101 = TI SN65176B, RS-485 Differential Bus Transceiver<br>
U102 = TI SN65176B, RS-485 Differential Bus Transceiver<br>
U103 = TI SN65176B, RS-485 Differential Bus Transceiver (FLIPPED 180 OF THE OTHER U10#)<br>
U200 = MP24670N (95%), Main buck, up to 36 V in, 2.5 A out — input stage regulator<br>
U201 = STM LD117, Logic LDO<br>
U400 = NXP LPC2364FBD100, ARM7TDMI-S, 128 kB flash, ~34 kB SRAM, USB device, Ethernet MAC, CAN, 4 UARTs,LQFP-100<br>
U401 = ATML 02DM, LIKELY A AT24C02D, EITHER WAY HAS 256 BYTE STORAGE<br>
U500 = UNPOPULATED<br>
U501 = NS LMC6482AIM, dual CMOS rail-to-rail input/output op amp<br>
U601 = UNPOPULATED<br>
P400 = UNPOPULATED HEADER<br>
Y400 = UNPOPULATED<br>
<br>
## ODU
U9 = BCM BCM4515K0LEG<br>
U20 = ALT 10M02SCU169I7G, Configuration-flash-based fabric<br>
- TTL/UART/OTHER(?): FPGA, N10 N11 RX TX pins<br>
<br>
U25 = NXP MK64FN1M0VLQ12, Cortex-M4 at 120 MHz, 1 MB flash, 256 kB SRAM, USB, multiple UARTs, Ethernet MAC<br>
- SPI: SPI1 SPI2<br>
- TTL/UART(?): MOT<br>
- I2C: No label, between this chip and BCM<br>
<br>
U32 = NXP LPC2103F, ARM7TDMI-S, only 32 kB flash<br>
- SPI: SPI0, a single pin
<br>

## IDU Mappings
#### I Guarantee Nothing
#### U400 (ARROW TO PIN 1) to Destination<br>
1 TO P400.13 TDO<br>
2 TO P400.5 TDI TO (BLANK) TO R402 TO D101 TO R105 TO U102<br>
3 TO P400.7 TMS<br>
4 TO P400.3 TRST TO (BLANK) TO R403 TO D101 TO R105 TO U102<br>
5 TO P400.9 TCK<br>
7 TO R312 TO J302<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;R313 TO J301<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;C308 TO VSS<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;D302 TO VDD 3.3<br>
10 VDDA 3.3<br>
11 VSSA<br>
13 VDCDC 3.3<br>
15 VSS<br>
17 TO P400.15 RESET AND RESET BUTTON<br>
19 VBAT 3.3<br>
23 TO Y400<br>
28 VDD 3.3<br>
31 VSS<br>
41 VSS<br>
42 VDCDC 3.3<br>
54 VDD 3.3<br>
55 VSS<br>
71 VDD 3.3<br>
72 VSS<br>
81 R334 TO D309 TO TZ303 TO J301<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TO TP308 GND_Detect (back of board)<br>
83 VSS<br>
84 VDCDC 3.3<br>
87<br>
90<br>
92<br>
94<br>
96 VDD 3.3<br>
97 VSS<br>
98 to U103<br>
100 TO P400.11 RTCK<br>
<br>

#### P400 HEADER AKA A JTAG HEADER
1 TO VDD 3.3<br>
2 TO VDD 3.3<br>
3 TO U400.4 TRST<br>
4 TO VSS<br>
5 TO U400.2 TDI<br>
6 TO VSS<br>
7 TO U400.3 TMS<br>
8 TO VSS<br>
9 TO U400.5 TCK<br>
10 TO VSS<br>
11 TO U400.100 RTCK<br>
12 TO VSS<br>
13 TO U400.1 TDO<br>
14 TO VSS<br>
15 TO 17 RESET AND RESET BUTTON<br>
16 TO VSS<br>
17 TO UNKNOWN. LIKELY WOULD BE DBGRQ, NOT AVAILABLE ON THE LPC2364FBD100<br>
18 TO VSS<br>
19 TO UNKNOWN. LIKELY WOULD BE DBGACK, NOT AVAILABLE ON THE LPC2364FBD100<br>
20 TO VSS<br>

Sources:<br>
https://www.nxp.com/part/LPC2364FBD100<br>
https://www.nxp.com/docs/en/data-sheet/LPC2364_65_66_67_68.pdf<br>