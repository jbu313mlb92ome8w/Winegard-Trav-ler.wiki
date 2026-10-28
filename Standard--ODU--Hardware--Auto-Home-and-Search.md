## Disabling Search
This is here because methods stopping Searching can affect the [Direct Motor Control](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Motors#direct-motor-control) menu. Direct Motor Control is the most capable option for motor control. 

#### Fun Facts
- The DVB> menu changes don't survive reboot so changing them to prevent Searching does not work. May potentially work if the Broadcom chip memory is written to, but the correct memory address(es) is not known.
- The initial Homing and Searching functionality appears to come from the IDU booting.

#### Method 1 - IDU Every Boot
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu.

Within approximately two seconds of the "POWER ON" message appearing, hold the "Enter" button on the IDU until "Enter User Menu?" prompt appears on the IDU display.<br>
No further interaction needed.

#### Method 2 - ODU/Serial Every IDU Boot #1 KISS
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu.
- Command needs to be put into the serial console AFTER the "BCM4515 Init Complete" and " !!" lines to stop the Home and Search. Although, it can be put into the console at anytime to stop Home or Search.
- If desired, Home can be run manually.<br>
- The IDU screen may flash complaining about something. Doesn't matter.

ODU>`reboot`

#### Method 3 - ODU/Serial Every IDU Boot #2 Homing
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu AFTER homing is complete.
- Homing still runs.
- These commands need to be put into the serial console as fast as possible during the boot sequence to beat the Search process from beginning. Although, they can be put into the console at anytime during the Search to stop it.
- The IDU screen may flash complaining about something. Doesn't matter.

ODU>`ngsearch`<br>
SearchNoGps>`s`

#### Method 4 - NVS Modification Demo Mode #1
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu AFTER fake lock sequence is complete.
- Will not Home or Search. Uses previous homing data to go to a safe location to simulate a satellite lock.
- This is the method I am going to use/investigate for dcmc > menu development.
- From boot, this setup takes around 60 seconds to complete.
- If desired, Home can be run manually after fake lock.

ODU>`nvs`<br>
NVS>`e 21 3`<br>
NVS>`s`<br>
NVS>`reboot`

#### Method 5 - NVS Modification Demo Mode #2
- Will generate random "??" and "SLK" serial output messages in dcmc > menu.
- Will not Home or Search. Turret does nothing until user input.
- If desired, Home can be run manually.

ODU>`nvs`<br>
NVS>`e 80 TRUE`<br>
NVS>`s`<br>
NVS>`reboot`

#### Method 4 and 5 Combined
- Will generate random "??" and "SLK" serial output messages in dcmc > menu.
- Method 5 is used.