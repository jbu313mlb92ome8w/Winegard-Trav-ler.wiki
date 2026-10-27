## Disabling Search
This is here because methods stopping Searching can affect the [Direct Motor Control](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Motors#direct-motor-control) menu.

#### Fun Facts
- The DVB> menu changes don't survive reboot so changing them to prevent Searching does not work. May potentially work if the Broadcom chip memory is written to, but the correct memory address(es) is not known.
- The initial Homing and Searching functionality appears to come from the IDU booting.

#### Method 1 - IDU Every Boot
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu.<br>

Within approximately two seconds of the "POWER ON" message appearing, hold the "Enter" button on the IDU until "Enter User Menu?" prompt appears on the IDU display.<br>
No further interaction needed.

#### Method 2 - ODU/Serial Every IDU Boot #1 KISS
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu.
- Command needs to be put into the serial console AFTER the "BCM4515 Init Complete" and " !!" lines to stop the Home and Search. Although, it can be put into the console at anytime to stop Home or Search.
- If desired, Home can be run manually.<br>
- The IDU screen may flash complaining about something. Doesn't matter.<br>
ODU>`reboot`

#### Method 3 - ODU/Serial Every IDU Boot #2 Homing
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu AFTER homing is complete.
- Homing still runs.
- These commands need to be put into the serial console as fast as possible during the boot sequence to beat the Search process from beginning. Although, they can be put into the console at anytime during the Search to stop it.
- The IDU screen may flash complaining about something. Doesn't matter.<br>
ODU>`ngsearch`<br>
SearchNoGps>`s`

#### Method 4 - NVS Modification Demo Mode #1
- Will NOT generate random "??" and "SLK" serial output messages in dcmc > menu AFTER fake lock sequence is complete.
- Will not Home or Search. Uses previous homing data to go to a safe location to simulate a satellite lock.
- This is the method I am going to use/investigate for dcmc > menu development.
- From boot, this setup takes around 60 seconds to complete.
- If desired, Home can be run manually after fake lock.<br>

ODU>`nvs`<br>
NVS>`e 21 3`<br>
NVS>`s`<br>
NVS>`reboot`

#### Method 5 - NVS Modification Demo Mode #2
- Will generate random "??" and "SLK" serial output messages in dcmc > menu.
- Will not Home or Search. Turret does nothing until user input.
- If desired, Home can be run manually.<br>
ODU>`nvs`<br>
NVS>`e 80 TRUE`<br>
NVS>`s`<br>
NVS>`reboot`

#### Method 4 and 5 Combined
- Will generate random "??" and "SLK" serial output messages in dcmc > menu.
- Method 5 is used.

## Indirect Motor Control - Safe Method

#### Fun Facts
- Contrary to what all MOT>`?` commands say about the `g` input pattern being "az sk el", it is actually "az el sk".
- Motor movements in MOT> are limited by the values in the NVS> menu, unlike the dcmc > menu (see below).
- Elevation moves on its own, followed by both the azimuth and skew moving at the same time. Which happens first seems to vary. I believe the elevation moving separately is actually a safety/hardware protection method. The elevation motor works the hardest having to move the most weight so all power is used for it to prevent overheating the drivers or having too much current go through the 6 pin 20AWG ~30' connection cord.

#### Method 1 Debug Port:
ODU>`mot`<br>
MOT>`?`<br>

Use the `g` command to move to desired degrees. Even if you don't want to move all three motors all three numbers are required.
`g 180 90 45`
- First # is Azimuth degrees
- Second # is Elevation degrees
- Third # is Skew degrees

The `a` command does two things. One, if only `a` is run it will list all of the current degree values of the motors. Two, if `a` is run with values it adjusts the current read degree to a new value. This could be used, VERY carefully, to allow the turret to reach degrees that are blocked by the MOT>/NVS> settings. Reversing the `a` command, say +10 then back to -10 may not work. Homing will undo any `a` command changes.<br> 
`a 0 +10`
- First # is motor
  - 0 = AZ
  - 1 = EL
  - 2 = SK
- Second # is the amount of degrees to adjust with "+" or "-".

- The above example will add 10° to the azimuth angle.
  - If the azimuth was 0°, the MOT> menu now sees the angle as 10°. 

## Direct Motor Control
This is the most capable option to control the motors.
- Allows any of the motors to be run at once at any time.
- Allows for interrupted position commands.
- NVS settings are not taken into account or need modified.
- MOT>`g` commands lift if EL is below 5° before moving, even if EL is staying the same.

#### Fun Facts
- SM EL motors have 10750 steps and LG EL motors have 20800 steps. This lines up with the information I have that the EL motors are different to handle different weight between satellite TV providers reflectors and LNBs.
- If you put in a `p` command with more steps than the turret can reach, the turret will attempt to get to the step number until a stall event occurs. 
- As far as I can tell, the random "??" and "SLK" serial output messages in the dcmc > menu are messages from the standard serial output leaking through. The dcmc > has its own serial control.
- The random "??" and "SLK" serial messages will not allow commands in the dcmc> menu. Copy and paste will sometimes work.

#### Method 1 Debug Port:
ODU>`motorcon`<br>
MCON>`run`<br>
dcmc >`?`<br>

#### Method 2 MOT/DCM Port:
- Board revisions from 2016 onwards have a TTL/UART port next to the main processor labelled "MOT". Solder on header and connect with 57600 baud and you will be in the dcmc > menu. There is no other menu access from this port.<br>
- Board revisions prior to 2016 have a separate 6P6C connector next to the debug port labelled "DCM". Connect to port with 57600 baud and you will be in the dcmc > menu. There is no other menu access from this port.<br>

The dcmc > allows for multiple `p` commands to be going at the same time. So `p 0 3300`, `p 1 0`, and `p 2 180` controls all three motors at once. Stacking motors in the same command does not work `p 0 3300 1 0 2 180` or `p 0 3300 p 1 0 p 2 180`. You can copy and paste into the console from a text file with each `p` command on a new line and that'll run all three at once. A new `p` command for the same motor will supersede any ongoing `p` command being executed.
- First # is motor
  - 0 = AZ
  - 1 = EL
  - 2 = SK
- Second # is steps

#### LG Motors
Used [ODU/2](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/ODU#odu-2) to gather values.

- dcmc >`i` (example)
  - Azimuth:
    - actual velocity = 0
    - commanded velocity = 0
    - target position = 0
    - steps/rev = 6600
    - polarity = 1
    - cmd = IDLE
    - position = 0
    - wrap pos = 0 command status = Cmd Complete
    - pwm = 0
  - Elevation:
    - actual velocity = 0
    - commanded velocity = 0
    - target position = -866
    - steps/rev = 20800
    - polarity = -1
    - cmd = IDLE
    - position = -865
    - command status = Cmd Complete
    - pwm = 0
  - Skew:
    - actual velocity = 0
    - commanded velocity = 0
    - target position = 0
    - steps/rev = 2400
    - polarity = 1
    - cmd = IDLE
    - position = 0
    - command status = Cmd Complete
    - pwm = 0
- AZ Degrees to Steps:
  - 0°: Stalls
  - Stow/0.05°: 1
  - Home/3°: 55
  - D Min/5°: 91
  - 45°: 825
  - 90°: 1650
  - 135°: 2475
  - 180°: 3300
  - 225°: 4125
  - 270°: 4950
  - 315°: 5775
  - 360°: 6600
  - 375°: 6875
  - 390°: 7149
  - 405°: 7425
  - 420°: 7700
  - 435°: 7974
  - 450°: 8250
    - Max° allowed in MOT> menu.
  - D Max/454°: Rejected
- EL Degrees to Steps:
  - D Max/95°: Will not reach.
  - Home/94.98°: 5488
  - 90°: 5200
  - 65°: 3755
  - 60°: 3466
  - 45°: 2600
  - 30°: 1733
  - 15°: 866
  - D Min/12°: 693
  - 0°: 0
    - Min allowed in MOT> menu, will not allow for -°. dcmc > does allow for -° in steps, `p 1 -866`.
  - -15°: -866
    - Used `p` command to get step to degree.
  - Stow/-58.51°: -3381
- SK Degrees to Steps:
  - D Min/-95°: -633
  - -90°: -600
  - -45°: -300
  - Home/Stow/0°: 0
  - 45°: 300
  - 90°: 600
  - D Max/95°: 633

"D" = Default NVS value.

#### SM Motors
Used [ODU/6](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/ODU#odu-6) to gather values.

- dcmc >`i` (example)
  - Azimuth:
    - actual velocity = 0
    - commanded velocity = 0
    - target position = 0
    - steps/rev = 6600
    - polarity = 1
    - cmd = IDLE
    - position = 0
    - wrap pos = 0 command status = Cmd Complete
    - pwm = 0
  - Elevation:
    - actual velocity = 0
    - commanded velocity = 0
    - target position = 0
    - steps/rev = 10750
    - polarity = -1
    - cmd = IDLE
    - position = 0
    - command status = Cmd Complete
    - pwm = 0
  - Skew:
    - actual velocity = 0
    - commanded velocity = 0
    - target position = 0
    - steps/rev = 2400
    - polarity = 1
    - cmd = IDLE
    - position = 0
    - command status = Cmd Complete
    - pwm = 0
- AZ Degrees to Steps:
  - Stow/0°: 0
  - Home/3°: 55
  - D Min/5°: 91
  - 45°: 825
  - 90°: 1650
  - 135°: 2475
  - 180°: 3300
  - 225°: 4125
  - 270°: 4950
  - 315°: 5775
  - 360°: 6600
  - 375°: 6875
  - 390°: 7149
  - 405°: 7425
  - 420°: 7700
  - 435°: 7974
  - 445°: 8158
    - Max useful degrees.
  - 446°: Gets confused. Direction of rotation varies.
    - If going clockwise it will partially go and then reject the command.
    - If going counterclockwise it will complete.
  - D Max/454°: 

- EL Degrees to Steps:
  - D Max/95°: Stalls
  - Home/94.97°: 2836
  - 90°: 2687
  - 65°: 1940
  - 60°: 1791
  - 45°: 1343
  - 30°: 895
  - 15°: 447
  - D Min/12°: 358
  - 0°: 0
    - Min allowed in MOT> menu, will not allow for -°. dcmc > does allow for -° in steps, `p 1 -866`.
  - -15°: -447
    - Used `p` command to get step to degree.
  - Stow/-58.87°: -1758

- SK Degrees to Steps:
  - D Min/-96.5°: Rejected
    - Not listed. Assumed.
  - -95°: -633
  - -90°: -600
  - -45°: -300
  - Home/Stow/0°: 0
  - 45°: 300
  - 90°: 600
  - 95°: 633
  - D Max/96.5°: 643

"D" = Default NVS value.


#### SM Motor Wires
Haven't compared to LG motors yet.<br>
AZ:
- Black: U33 / CHIP: 4564 (ICON) AC (ICON) .W66C
- Brown:
- Red: TP92/93/100 & GND (ALL CONNECTED TO EACH OTHER)
- Orange:
- Yellow: TP46 & U19 (ALL CONNECTED TO EACH OTHER)
- Green: U35 / CHIP: 4564 (ICON) AC (ICON) .W66C

EL:
- Black: TP88 & U34 / CHIP: 4564 (ICON) AC (ICON) .W66C
- Brown: TP91 & 
- Red: TP92/93/100 & GND (ALL CONNECTED TO EACH OTHER)
- Orange: 
- Yellow: TP46 & U19 (ALL CONNECTED TO EACH OTHER)
- Green: U36 / CHIP: 4564 (ICON) AC (ICON) .W66C

SK:
- Black: U38 / CHIP: 4564 (ICON) AC (ICON) .W66C
- Brown:
- Red: TP92/93/100 & GND (ALL CONNECTED TO EACH OTHER)
- Orange:
- Yellow: TP46 & U19 (ALL CONNECTED TO EACH OTHER)
- Green: U37 / CHIP: 4564 (ICON) AC (ICON) .W66C