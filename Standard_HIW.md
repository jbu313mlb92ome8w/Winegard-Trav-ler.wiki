 - There’s a debug port on the ODU board that can be directly plugged into and controlled without the need for the IDU. I actually don’t see any less information from connecting to the ODU directly than from using the IDU to ODU. I think it all gets passed through and the only thing the IDU does is give the user a UI to control basic options and sends them to the ODU. Caveat, the IDU does print out ODU connection errors if it cannot be connected to.
<br>

- When the ODU is “bricked” the IDU will power cycle the 48v to reboot the ODU three times before stopping. The IDU will need power cycled before voltage is applied again. Don't let this set you down the path of checking for power failures first. If you changed a setting and the ODU is no longer available, the first suspect is a bad setting. The IDU debug will report the power cycling and the screen will report an antenna failure.
<br>

- Related to the above, you can pull the ODU out of the turret and tinker with it on the “bench”. Just need power and debug, no motors.
<br>

- The IDU can be used to “unbrick” the ODU. After the IDU boots you can hold enter and get a menu. There’s an option to “reflash”. I believe it forces the ODU to use the default values in the NVS menu. Either way it worked for when my ODU refused to fully boot. The factory reset option didn’t fix whatever I had broke.
  - Presumably setting the minimum elevation to -25 is what caused the no boot. 0 did work though.
<br>

- All of the wire connectors (except the debug) are “Micro-Fit 3.0mm Pitch”.
<br>

- All hardware is SAE, not metric.
<br>

- More advanced and probably not needed, there is a TTL header labelled "MOT" on the ODU that gives direct access to the motor control menu (dcmc). I haven’t play with it much. Maybe it will allow for motor control commands to override an existing executing one?
<br>

- The debug ports use RS422 from my understanding. I know testing has shown RS485 hardware chains work. The silkscreen on the back of the IDU and ODU have the pins labeled as RA, RB, TA, TB. From what I’ve gathered that’s RS422. When using a RS485 to USB adapter it would not work. Maybe the hardware chains using RS485 somehow gets the RS422 to work good enough. Using the RS485 chain could also be leading to missed commands during operation.
<br>

- The debug and six pin connector both use RS422. The only difference is the positive power. The debug +power wire is connected to the 5v rail. I haven’t tried putting the 5v to the debug port. I think it would just power the 5v rail and down convert to the 3.3v rail with the onboard power system. I haven’t felt the need to be that brave yet though. The six pin connector uses 48v.
<br>