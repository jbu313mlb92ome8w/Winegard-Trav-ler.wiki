# IDU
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

# ODU
U9 = BCM BCM4515K0LEG<br>
U20 = ALT 10M02SCU169I7G, Configuration-flash-based fabric<br>
U25 = NXP MK64FN1M0VLQ12, Cortex-M4 at 120 MHz, 1 MB flash, 256 kB SRAM, USB, multiple UARTs, Ethernet MAC<br>
U32 = NXP LPC2103, ARM7TDMI-S, only 32 kB flash<br>

# IDU Mappings
#### I guarantee Nothing
U400 to Destination<br>
1 TO U400, ARROW TO PIN 1<br>
2 TO P400.5 TO (BLANK) TO R402 TO D101 TO R105 TO U102<br>
4 TO P400.3 TO (BLANK) TO R403 TO D101 TO R105 TO U102<br>
7 TO R312 TO J302<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;R313 TO J301<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;C308 TO VSS<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;D302 TO VDD 3.3<br>
10 VDDA 3.3<br>
11 VSSA<br>
13 VDCDC 3.3<br>
15 VSS<br>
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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TO TP308 GND_Detect (back of board)<br>
83 VSS<br>
84 VDCDC 3.3<br>
87<br>
90<br>
92<br>
94<br>
96 VDD 3.3<br>
97 VSS<br>
98 to U103<br>
100 TO P400.11<br>