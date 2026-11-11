## Fun Facts
- If you strip off all of the satellite hardware (reflector, LNB arm, skew mounting hardware) both the SM and LG have the same four hole skew motor plate pattern and use the same threads of bolts. Could be useful for making a universal antenna mount bracket.
- There’s a debug port on the ODU board that can be directly plugged into and controlled without the need for the IDU. I actually don’t see any less information from connecting to the ODU directly than from using the IDU to ODU. I think it all gets passed through and the only thing the IDU does is give the user a UI to control basic options and sends them to the ODU. Caveat, the IDU does print out ODU connection errors if it cannot be connected to.
- The ODU can be removed from the turret and to tinker with it on the “bench”. Just need power and debug, no motors.
- When plugging in a 48v into the ODU you get a "snap". That is a burst of current hitting the components, specifically charging the capacitors. That is not good for them. Not instantly breaking, but does cause them to wear quicker. An inrush current limiter (ICL) would  preferably be used to prevent the sudden surge. I am looking for a 48v compatible ICL, but have not found one yet. 
  - To feed 48v power directly to the ODU I have made a pigtail using the “Micro-Fit 3.0mm Pitch” connection with a barrel plug for the power wires, green and yellow. In this configuration the data wires are not needed as the purpose is to use the debug port on the ODU. No two RS422 connections can be made at the same time and have them both work. Check your colors and the voltage on the ODU connector before making such a pigtail. That is why I am not listing the power specifics of my power wires.

## Satellite Dish Packages:
- SK-1000 (DN/BTV 1000)
  - Reflector Size: 25.375" x 20.25"
  - Full Length of LNB Arm: 22"
- SK-3003 (DTV Triple)
- SK-3005 (DTV Slimline 3x LNB)
- SK-7003 (SD)
  - Includes GPS. Per a forum post (didn't keep the link), used to restrict service area.
- SK-7007 (SD)
  - Includes GPS. Per a forum post (didn't keep the link), used to restrict service area. 
- SK-SWM3 (DTV Slimline 1x LNB)
  - Reflector Size: 32.25" x 23.875"
  - Full Length of LNB Arm: 22.375"
<br>

## Hardware Versions:
- LG-2112
  - Per a Windergard Installer, the LG has larger motors for the larger DirectTV and Shaw reflectors.
  - Can be converted to the smaller Dish Network satellite package.
- SM-0022
  - Per a Windergard Installer, the SM has smaller motors for the smaller Dish Network reflector.
  - Can NOT be converted to the other satellite packages as the smaller EL motor can not support the extra weight.
- Also, the four digits are the password to the "Select Antenna" menu. Probably shouldn't change between LG and SM since there are motor differences between the two units. However, it is useful if changing your satellite provider, as that is where this option lives. 
  - So 2112 for the LG antenna selection menu.
  - So 0022 for the SM antenna selection menu.

Under the LG or SM menu you can select your provider and what I presume is the LNB type.
<br>

Official Help:<br>
https://help.winegard.com/portal/en/kb/mobile-tv-products/mobile-satellite-antennas/trav-ler
<br>

Sources:<br>
https://www.youtube.com/watch?v=1y_WggaG2cw
- How I made the connection with the LG ans SM codes.

https://rvsatellite.com/support/winegard/<br>
https://www.rvsatellite.com/Manuals/Winegard/SK-1000.pdf<br>
https://rvsatellite.com/wp-content/uploads/2021/10/2452238-Travler-SK-1000-Hyrbid-Rev9-7-20_web.pdf<br>
https://www.rvsatellite.com/Manuals/Winegard/2452126_travler.pdf<br>
https://www.rvsatellite.com/Manuals/Winegard/2452133_travler_3005.pdf