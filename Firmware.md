See `Code` page for available known `.bin` files.<br>
The bin files are labeled as follows:<br>
(IDU/ODU)_(#)_(ver)_(oe/pf).bin<br>
  - "oe" is for `.bin` files that have not used (to my knowledge) the "Reflash Mode" on the IDU.
  - "pf" is for IDUs the have used the "Reflash Mode" or ODUs that have been flashed by either the IDU or, if determined to be an option, by a user.<br>

IDU and ODU numbers do not correspond to each other unless there is a `@` with the numbers.<br>

## IDU
- @1
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Week Year of Manufacture: 52/16
  - SW Ver: 3.00.02
- 2
  - Part Number 1: 2700889_R2
  - Part Number 2: 2764889_R2
  - Board Version: APR 2014
  - Week Year of Manufacture: 
  - SW Ver: 3.00.02
- 3
- 4
- 5
- 6
- 7
- 8

JTAG: (As I connect/use, see [JTAG Header](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard_CHIPS#p400-header-aka-a-jtag-header) for full pinout)<br>
| Column | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|-----|---|---|---|---|---|---|---|---|---|----|
| Top Row | KNU | KNU | KNU | TDO | KNU | TCK | TMS | TDI | TRST | VCC |
| Bottom Row | GND | GND | GND | GND | GND | GND | GND | GND | GND | VCC |

## ODU
- @1
  - Lots of unknowns as the `bl` with the `ld` commands were used. DO NOT DO THAT!
  - A hex of "deadbeef" was used somewhere in the version info. Probably a checksum.
- 2
- 3
- 4
- 5
- 6