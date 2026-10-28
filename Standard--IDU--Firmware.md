Firmware versions appear to be consistent across the IDUs. The two known versions are v1.00.38 and v3.00.02.
- v1.00.38
  - For v1.10 ODU firmware.
- v3.00.02
  - For v1.12 ODU firmware.

Currently there is no known way to interact with the IDU software in any way.<br>
Extracting the firmware from the IDU is straightforward. Connect to the [JTAG port](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard--IDU--Hardware--JTAG) and run `dump_image idu.bin 0x0 0x20000`. Should at most take three seconds.