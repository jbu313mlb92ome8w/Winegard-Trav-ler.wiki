See [IDU Codebase](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/tree/main/IDU) for the IDU `.bin`s and related files broke down per IDU.<br>

Known IDU and ODU numbers do not correspond to each other unless there is a `@` with the numbers.<br>

## Fun Facts:
- The IDU can detect what ODU is connected on its own. However, to properly home the ODU the correct antenna needs selected in the User Menu > Installation (0000) > Select Antenna > LG Mount (2112) or SM Mount (0022). See [Hardware Versions](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard#hardware-versions) for more details.
- For easier PCB extraction remove fuse before removing allen screws. The fuses are difficult to remove. 
- All of the 3 amp fuses are installed upside down from the factory.
- The rear rubber feet do not need to be removed to get out the screws. Flip up the feet just enough to get the 5/64th or 2mm allen in and they can be taken out. 5/64th or 2mm fit the same for allen screw (in the kit I'm currently using).
- Per the sticker inside the IDU, IDU stands for Interface Data Unit.
- There the same buttons build on the PCB as there are on the enclosure, plus a Reset button.
- The sticker on the bottom of the enclosure matches the internal sticker.
- I believe the #s after the "Part Number 1" on the PCB are a serial number. The "IDU Serial #" in the IDU menu shows "UNPROGRAMMED"; likely to streamline mass programming of the units.
- Some components are different between boards. This appears to link to the "Fabricator Version?" field.
  - The current noticed component differences are:
    - C316, D300
      - Further investigation needed for full component list. 
- It is not known what "Large Digit" represents but varies on the boards. Maybe a work shift number, but is not near the other manufacture info.
- A standard 16x2 (1602) LCD can mount to a unmounted (out of the case) IDU. The reason the IDU has to be unmounted is that the OEM IDU LCD needs the header at the bottom left, when looking at the screen side. The run of the mill LCDs have the header at top left. That means a standard LCD will be hanging below the top of the IDU when mounted.
  - The OEM LCD has dual headers, top and bottom left with 16 pins each. Only the bottom left is populated, but all the pins show continuity to its corresponding top header pin.
  - Always check your voltage pins before hooking up a screen to prevent damage. All the screens I've found have had the same pin layout, but you never know.
  - I've only found RGB LCDs with headers that have a bottom left mounting header. They are usually dual headers, top and bottom left, but have 18 pins vs the standard 16.
  - A screen needs to be connected for the IDU to boot. I've tried a fully working screen, half working display (left half only), and a screen with a loose bezel/poor zebra strips connection. All of these have worked to get the IDU to boot.

## JTAG: (As I connect/use, see [JTAG Header](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard_CHIPS#p400-header-aka-a-jtag-header) for full pinout)<br>
| Column | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|-----|---|---|---|---|---|---|---|---|---|----|
| Top Row | UNK | UNK | KNU | TDO | KNU | TCK | TMS | TDI | TRST | VCC |
| Bottom Row | GND | GND | GND | GND | GND | GND | GND | GND | GND | VCC |
- KNU = Known Not Used
- My wires
  - TR: BU YE WH GR WH RD
  - BR: BA

Extracted firmware from PN: 2768889, the sticker on the IDU. SM or LG models do not matter as that relates to the ODU.