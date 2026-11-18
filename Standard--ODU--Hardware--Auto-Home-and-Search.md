This is here because methods stopping Search can affect the [Direct Motor Control](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Motors#direct-motor-control) menu. Direct Motor Control is the most capable option for motor control.

## Manual Homing
Homing can be run at any time.

ODU>`home`<br>
HOME>`h`<br>

## Powering Off
If you use a custom antenna or just don't want the Trav'ler to stow when powering off DO NOT use the Power button by itself. To power off without stowing press Power and Select together. Or pull the power plug and start normally after.

## Disabling Auto Home and Search

#### Fun Facts
- The DVB> menu changes don't survive reboot so changing them to prevent Searching does not work. May potentially work if the Broadcom chip memory is written to, but the correct memory address(es) is not known.
- The initial Homing and Searching functionality appears to come from the IDU booting.

#### Method 1 - IDU Every Boot
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu.
- Within approximately two seconds of the "POWER ON" message appearing, hold the "Enter" button on the IDU until "Enter User Menu?" prompt appears on the IDU display.<br>No further interaction needed.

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
- Will not Home or Search. Uses previous homing data to go to a safe location to simulate a satellite lock; even fakes peeking.
  - SM and LG models both got to approximately AZ 406° EL 43° SK -30°. 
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

#### Method 6 - Ditch the IDU
The IDU is not mandatory for ODU operation. The ODU will not auto Home or Search if an IDU is not connected. 
- There’s a debug port on the ODU board that can be directly plugged into and controlled without the need for the IDU.
- 2014 ODUs are the only boards with a builtin replaceable fuse, be sure to have one in this setup. 
- When plugging in a 48v into the ODU you get a "snap". That is a burst of current hitting the components, specifically charging the capacitors. That is not good for them. Not instantly breaking, but does cause them to wear quicker. An inrush current limiter (ICL) would  preferably be used to prevent the sudden surge. I am looking for a 48v compatible ICL, but have not found one yet. 
  - For a direct Debug port connection: To feed 48v power directly to the ODU I have made a pigtail using the “Micro-Fit 3.0mm Pitch” connection with a barrel plug for the power wires, green and yellow. In this configuration the data wires are not needed as the purpose is to use the debug port on the ODU. No two RS422 connections can be made at the same time and have them both work. Check your colors and the voltage on the ODU connector before making such a pigtail.
> [!CAUTION]
> The BELOW NOTES ARE FOR DEVELOPMENT. DO NOT USE.
>  - For a 6 pin connector only setup (to be able to use the OEM 30' cable): To feed 48v DC power directly to the ODU make a pigtail using the “Micro-Fit 3.0mm Pitch” connection with a barrel plug for the power wires, Yellow(+) and Green(-). An inrush current limiter is recommended for the 48v power input. Then connect the Orange(RA), Red(RB), Brown(TA), Black(TB) data cables and the Green(-) to a connector (likely a 6P6C).
>    - Green Ground Continuity: .25Ω
>    - Red Ground Continuity: 32Ω
>    - Black Ground Continuity: 25.75Ω
>    - Does not include subtracting the resistance of the probes.