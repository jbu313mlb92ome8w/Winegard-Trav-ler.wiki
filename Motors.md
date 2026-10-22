## Direct Motor Control

#### Fun Facts
SM EL motors have 10750 steps and LG EL motors have 20800 steps. This lines up with the information I have that the EL motors are different to handle different weight between satellite TV providers reflectors and LNBs.

#### Method 1 Debug Port:
ODU>`motorcon`<br>
MCON>`run`<br>
dcmc >`?`<br>
#### Method 2 MOT/DCM Port:
- Board revisions from 2016 onwards have a TTL/UART port next to the main processor labelled "MOT". Solder on header and connect with 57600 baud and you will be in the dcmc > menu. There is no other menu access from this port.<br>
- Board revisions prior to 2016 have a separate 6P6C connector next to the debug port labelled "DCM". Connect to port with 57600 baud and you will be in the dcmc > menu. There is no other menu access from this port.<br>

The dcmc > allows for multiple `p` commands to be going at the same time. So `p 0 3300`, `p 1 0`, and `p 2 180` controls all three motors at once. Stacking motors in the same command does not work `p 0 3300 1 0 2 180` or `p 0 3300 p 1 0 p 2 180`. A new `p` command for the same motor will supersede any ongoing `p` command being executed.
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