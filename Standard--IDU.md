See [IDU Codebase](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/tree/main/IDU) for the IDU `.bin`s and related files broke down per IDU.<br>

[Known IDU](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard--IDU--Known) and [Known ODU](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard--ODU--Known) numbers do not correspond to each other unless there is a `@` with the numbers.<br>

## Fun Facts:
- The IDU can detect what ODU is connected on its own. However, for the IDU issued Homing command the correct ODU antenna needs selected in the User Menu > Installation (0000) > Select Antenna > LG Mount (2112) or SM Mount (0022). See [Hardware Versions](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard--ODU--Hardware#hardware-versions) for more details.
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