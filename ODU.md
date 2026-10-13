See [ODU](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/tree/main/ODU) for the ODU `.bin`s and related files broke down per ODU.<br>
The bin files are labeled as follows:<br>
(IDU/ODU)_(#)_(ver)_(oe/pf).bin<br>
  - "oe" is for `.bin` files that have not used (to my knowledge) the "Reflash Mode" on the IDU.
  - "pf" is for IDUs the have used the "Reflash Mode" or ODUs that have been flashed by either the IDU or, if determined to be an option, by a user.<br>

IDU and ODU numbers do not correspond to each other unless there is a `@` with the numbers.<br>

## Fun Facts:
- ODUs have lots of variants compared to the IDUs.
- Theory, the non Broadcom boards may be able to be used as a SDR?
- The ODU Metal PCB Cover Sticker lists the satellite package. See [https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard#satellite-dish-hardware-package-models](Satellite Dish Packages) for the list.
- The it is no know what "Large Digit" represents but varies on the boards. Maybe a work shift number, but is not near the other manufacture info.
- Some components are different between boards. This appears to link to the "Fabricator Version?" field. 

## The Good Stuff
#### ODU: @1
- Display/Debug:
  - SW Ver: UNKNOWN
    - Pulls from ODU>`header` "Software Version:"
  - HW Ver: UNKNOWN
    - Pulls from ODU>`id` "Board Rev:"
- Board Front: (Bottom Center)
  - Part Number 1: 2700974 Rev B
  - Part Number 2: 2762974
  - Part Number 3: 2766974
  - Board Version: MAR 2016
  - Large Digit: 2
    - Bottom Left of board.
- Board Rear: (Top Left)
  - Fabricator Version?: MTL M
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 51/16
  - Sticker: NA
- Chips:
  - PCPU: NXP MK64FN1M0VLQ12
  - SCPU: NXP LPC2103F
  - MEM: ALT 10M02SCU169I7G
  - Radio: BCM BCM4515K0LEG
- ODU Metal PCB Cover Sticker:
  - Arrow: SK-1000~################
  - Large: 2765974##########
    - Background: NA
- Motor Hardware: SM-0022
- Notes: 
  - Any unknowns are from the `bl` with the `ld` commands were used. DO NOT DO THAT!
  - A hex of "deadbeef" was used somewhere in the version info. Probably a checksum.

#### ODU: 2
- Display/Debug:
  - SW Ver: 1.12.68
    - Pulls from ODU>`header` "Software Version:"
  - HW Ver: Rev 6
    - Pulls from ODU>`id` "Board Rev:"
- Board Front: (Bottom Center)
  - Part Number 1: 2700989 Rev A
  - Part Number 2: 2762989
  - Part Number 3: 2766989
  - Board Version: MAY 2017
  - Large Digit: 2
- Board Front: (Bottom Right)
  - Fabricator Version?: STM-5
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 08/21
  - Sticker: SWD#####
- Chips:
  - PCPU: NXP MK64FN1M0VLQ12
  - SCPU: NXP LPC2103F
  - MEM: ALT 10M02SCU169I7G
  - Radio: BCM BCM4515K0LEG
- ODU Metal PCB Cover Sticker:
  - Arrow: SKM-300~################
  - Large: 2769989##########
    - Background: NA
- Motor Hardware: LG-2112
- Notes:

#### ODU: 3
- Display/Debug:
  - SW Ver: 1.12.68
    - Pulls from ODU>`header` "Software Version:"
  - HW Ver: Rev 6
    - Pulls from ODU>`id` "Board Rev:"
- Board Front: (Bottom Center)
  - Part Number 1: 2700989 Rev A
  - Part Number 2: 2762989
  - Part Number 3: 2766989
  - Board Version: MAY 2017
  - Large Digit: 2
- Board Front: (Bottom Right)
  - Fabricator Version?: MTL M
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 45/19
  - Sticker: SWD#####
- Chips:
  - PCPU: NXP MK64FN1M0VLQ12
  - SCPU: NXP LPC2103F
  - MEM: ALT 10M02SCU169I7G
  - Radio: BCM BCM4515K0LEG
- ODU Metal PCB Cover Sticker:
  - Arrow: SK-SWM3~################
  - Large: 2769989##########
    - Background: NA
- Motor Hardware: LG-2112
- Notes:

#### ODU: 4
- Display/Debug:
  - SW Ver: 1.12.23
    - Pulls from ODU>`header` "Software Version:"
  - HW Ver: Rev 5
    - Pulls from ODU>`id` "Board Rev:"
- Board Front: (Bottom Center)
  - Part Number 1: 2700989 Rev A
  - Part Number 2: 2762989
  - Part Number 3: 2766989
  - Board Version: MAY 2017
  - Large Digit: 2
- Board Front: (Bottom Right)
  - Fabricator Version?: MTL M
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 18/18
  - Sticker: SWD#####
- Chips:
  - PCPU: NXP MK64FN1M0VLQ12
  - SCPU: NXP LPC2103F
  - MEM: ALT 10M02SCU169I7G
  - Radio: BCM BCM4515K0LEG
- ODU Metal PCB Cover Sticker:
  - Arrow: SK-SWM3~################
  - Large: 2769989##########
    - Background: Blue
- Motor Hardware: LG-2112
- Notes:

#### ODU: 5
- Display/Debug:
  - SW Ver: 

  - HW Ver: 

- Board Front: (Bottom Center)
  - Part Number 1: 2700754 Rev A
  - Part Number 2: 2762754 Rev A
  - Part Number 3: NA
  - Board Version: NOV 2012
  - Large Digit: NA
- Board Front: (Top Center)
  - Sticker: SWM#####
- Board Rear: (Center Center)
  - Fabricator Version?: MTL M
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 21/15
- Chips:
  - PCPU: OKI L67Q5003A-NNN
  - SCPU: NXP LPC2103F
  - MEM: IDT 71V416 S12
  - Radio: ENTROPIC CX24114-15Z
  - Glue(?): XILINX XC9572XL VG44
  - Needs more investigation.
- ODU Metal PCB Cover Sticker:
  - Arrow: SK-1000~################
  - Large: 2764754##########
    - Background: Blue
- Motor Hardware: SM-0022
- Notes:
  - This board is fascinating. Completely different from the board versions of 2016 onwards.
  - Next to the DEBUG port is another 6P6C portr labeled DCM. May be DC Motor control port as there is not a MOT TTL header like on later versions. 
    - The MOT port on the later versions gives direct control to the Motor menu.
  - Several labeled JTAG ports.

#### ODU: 6
- Display/Debug:
  - SW Ver: 1.12.64
    - Pulls from ODU>`header` "Software Version:"
  - HW Ver: Rev 6
    - Pulls from ODU>`id` "Board Rev:"
- Board Front: (Bottom Center)
  - Part Number 1: 2700989 Rev A
  - Part Number 2: 2762989
  - Part Number 3: 2766989
  - Board Version: MAY 2017
  - Large Digit: 1
- Board Front: (Bottom Right)
  - Fabricator Version?: STM-5
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 46/19
  - Sticker: SWD#####
- Chips:
  - PCPU: NXP MK64FN1M0VLQ12
  - SCPU: NXP LPC2103F
  - MEM: ALT 10M02SCU169I7G
  - Radio: BCM BCM4515K0LEG
- ODU Metal PCB Cover Sticker:
  - Arrow: SK-1000~################
  - Large: 2769989##########
    - Background: Red
- Motor Hardware: SM-0022
- Notes:

#### ODU: Layout
- Display/Debug:
  - SW Ver: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Pulls from ODU>`header` "Software Version:"
  - HW Ver: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Pulls from ODU>`id` "Board Rev:"
- Board Front: (Bottom Center)
  - Part Number 1: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Part Number 2: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Part Number 3: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Board Version: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
- Board Front: (Bottom Right)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
- Chips:
  - PCPU: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - SCPU: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - MEM: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Radio: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
- ODU Metal PCB Cover Sticker:
  - Arrow: !!!!!!!~################
  - Large: !!!!!!!##########
    - Background: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
- Motor Hardware: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
- Notes:
  - !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!