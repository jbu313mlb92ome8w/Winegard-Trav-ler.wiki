More or less this is a notes page. Some items may be listed elsewhere.<br>
Page is being phased out as the wiki develops.

- When the ODU is “bricked” the IDU will power cycle the 48v to reboot the ODU three times before stopping. The IDU will need power cycled before voltage is applied again. Don't let this set you down the path of checking for power failures first. If you changed a setting and the ODU is no longer available, the first suspect is a bad setting. The IDU debug will report the power cycling and the screen will report an antenna failure.
<br>

- The IDU can be used to “unbrick” the ODU. After the IDU boots you can hold enter and get a menu. There’s an option to “reflash”. I believe it forces the ODU to use the default values in the NVS menu. Either way it worked for when my ODU refused to fully boot. The factory reset option didn’t fix whatever I had broke.
  - Presumably setting the minimum elevation to -25 is what caused the no boot. 0 did work though.
  - The reflash method will not recover a bootloder mishap: `bl` menu and `ld` command. DO NOT DO IT!