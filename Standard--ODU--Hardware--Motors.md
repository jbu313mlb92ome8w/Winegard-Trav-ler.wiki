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