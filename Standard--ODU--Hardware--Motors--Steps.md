#### Builtin Angle to Steps
Just discovered this method to get steps, would've saved me a lot of time getting the below. See [Angle to Step(atos) Table](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/tree/main/ODU/Helpers#angle-to-stepatos-table) for automated script.

ODU>`mot`<br>
MOT>`atos motor angle`
 - Result: Steps = #

#### LG Motors
Used [ODU/2](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard--ODU--Known#odu-2) to gather values.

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
Used [ODU/6](https://github.com/jbu313mlb92ome8w/Winegard-Trav-ler/wiki/Standard--ODU--Known#odu-6) to gather values.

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