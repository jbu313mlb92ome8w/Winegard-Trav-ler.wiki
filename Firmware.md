See `Code` page for available known `.bin` files.<br>
The bin files are labeled as follows:<br>
(IDU/ODU)_(#)_(ver)_(oe/pf).bin<br>
  - "oe" is for `.bin` files that have not used (to my knowledge) the "Reflash Mode" on the IDU.
  - "pf" is for IDUs the have used the "Reflash Mode" or ODUs that have been flashed by either the IDU or, if determined to be an option, by a user.<br>

IDU and ODU numbers do not correspond to each other unless there is a `@` with the numbers.<br>

## IDU

### Fun Facts:
- For easier PCB extraction remove fuse before removing allen screws. The fuses are difficult to remove. 
- All of the 3 amp fuses are installed upside down from the factory.
- The rear rubber feet do not need to be removed to get out the screws. Flip up the feet just enough to get the 5/64th or 2mm allen in and they can be taken out. 5/64th or 2mm fit the same for allen screw (in the kit I'm currently using).
- Per the sticker inside the IDU, IDU stands for Interface Data Unit.
- There the same buttons build into the PCB as there are on the metal box, plus a Reset button.

### The Good Stuff:

#### IDU: @1
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: 2
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: MTL M
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 52/16
  - Sticker: 2768889##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
    - `dumped !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
  - Checksum: ``
- Notes: Bad screen.

#### IDU: 2
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 46/20
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image idu_2_v3.00.02_oe.bin 0x0 0x20000`
    - `dumped 131072 bytes in 2.811000s (45.535 KiB/s)`
  - Checksum: ``
- Notes: 

#### IDU: 3
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 12/18
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image idu_3_v3.00.02_oe.bin 0x0 0x20000`
    - `dumped 131072 bytes in 2.819000s (45.406 KiB/s)`
  - Checksum: ``
- Notes: Brand New/Never Used?

#### IDU: 4
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: 1
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: STM-5
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 06/21
  - Sticker: 2768889#########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet: 
  - `dump_image idu_4_v3.00.02_oe.bin 0x0 0x20000`
    - `dumped 131072 bytes in 2.783000s (45.994 KiB/s)`
  - Checksum: ``
- Notes: Mechanical removal of adhesive.

#### IDU: 5
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit : 2
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: STM-5
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 18/20
  - Sticker: 2768889#########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image idu_5_v3.00.02_oe.bin 0x0 0x20000`
    - `dumped 131072 bytes in 2.803000s (45.665 KiB/s)`
  - Checksum: ``
- Notes: Likely opened previously as the only rear rubber feet are missing (the ones in the way of the screws).

#### IDU: 6
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
    - `dumped !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
  - Checksum: ``
- Notes: 

#### IDU: 7
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
    - `dumped !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
  - Checksum: ``
- Notes: 

#### IDU: 8
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
    - `dumped !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
  - Checksum: ``
- Notes: 

#### IDU: Layout
- Display/Debug:
  - SW Ver: 
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 
  - Part Number 2: 
  - Board Version: 
  - Large Digit: 
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: 
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 
  - Sticker: 2768889#########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image`
  - dumped
  - Checksum: ``
- Notes: 

#### IDU: Prefilled v3
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
    - `dumped !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
  - Checksum: ``
- Notes: 

#### IDU: Prefilled v1
- Display/Debug:
  - SW Ver: 3.00.02
  - HW Ver: 3
- Board Front: (Bottom Center)
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Large Digit: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Unknown what is represents.
- Board Rear: (Bottom Left)
  - Fabricator Version?: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!##########
    - I believe the # are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- OpenOCD Over Telnet:
  - `dump_image !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
    - `dumped !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
  - Checksum: ``
- Notes: 

#### JTAG: (As I connect/use, see [JTAG Header](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard_CHIPS#p400-header-aka-a-jtag-header) for full pinout)<br>
| Column | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|-----|---|---|---|---|---|---|---|---|---|----|
| Top Row | UNK | UNK | KNU | TDO | KNU | TCK | TMS | TDI | TRST | VCC |
| Bottom Row | GND | GND | GND | GND | GND | GND | GND | GND | GND | VCC |
- KNU = Known Not Used
- TR: bu ye wh gr wh rd
- BR: ba

## ODU
#### ODU: @1
- Display/Debug:
  - SW Ver: UNKNOWN
  - HW Ver: 
- Board Front: (Bottom Center)
  - Part Number 1: 2700974 Rev B
  - Part Number 2: 2762974
  - Part Number 3: 2766974
  - Board Version: MAR 2016
  - Large Digit: 2
    - Bottom Left of board.
    - Unknown what is represents.
- Board Rear: (Top Left)
  - Fabricator Version?: MTL M
    - Some components are different between boards.
  - UL PCB Flammability Rating: 94V-0
  - Week/Year of Manufacture: 51/16
-IDU Metal PCB Cover Sticker: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
 - Sticker has satellite package. See [https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard#satellite-dish-hardware-package-models](Satellite Dish Packages) for list.
- Notes: 
  - Any unknowns are from the `bl` with the `ld` commands were used. DO NOT DO THAT!
  - A hex of "deadbeef" was used somewhere in the version info. Probably a checksum.

#### ODU: 2

#### ODU: 3

#### ODU: 4

#### ODU: 5

#### ODU: 6

- Layout
  - Part Number 1: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Part Number 2: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Part Number 3: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Board Version: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Week/Year of Manufacture: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - SW Ver: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - HW Ver: !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  - Notes:

