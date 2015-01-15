### Power Connections
* The main power switch is located between the legs, on the underside of the torso. Flip the switch towards the front of the robot to enable main power, flip the switch towards the rear of the robot to disable main power. Do not attempt to disable power while robot is actively walking, rather pull the power plug from the back of the robot in case of emergency or uprising. 
* This main power switch harness handles switching the main power on/off. The output goes to the robot's Subcontroller, which in turn supplies power to the Intel NUC SBC. The input of this connection is the Black/Red power cable terminated in a Male Deans T-Connector plug coming out of the back of the robot's torso. 
* Tethered power can be supplied to the robot via the included 12v 10amp power supply + Barrel Jack to Female Deans T-Connector adapter. Powering the robot via 12v 10amp Power Supply should be reserved for basic testing, programming, and motion page creation only. While the robot can technically walk using this power supply, the servos are too powerful to operate at full torque while on tethered power and can cause instability. To test walking gaits and remote control demos, please power the robot using the integrated LiPo batteries.

### LiPo battery power
* [LiPo Battery Guide](http://learn.trossenrobotics.com/index.php/getting-started-with-the-arbotix/11-lipo-battery-guide)
* Battery power can be supplied to the robot for untethered use via the integrated pair of 2S 7.4v 2000mAh LiPo batteries. These two batteries are connected in series using the Y-Splitter Series LiPo Cable supplied. The Y-Splitter has two Male T-Connector plugs and one Female T-Connector plug. The Male plugs are connected to each respective battery pack, and the Female plug is connected to the main power input. (Picture)
* Always use a LiPo Battery monitor when operating the robot on untethered battery power. If the batteries are drained too low, the robot will become unstable and the batteries can be damaged. 
* Please use caution charging or using LiPo Batteries. These batteries can cause fires if improperly used, charged, or discharged. We recommend removing the batteries prior to charging the robot, and to never leave the batteries unattended while charging.


### Intel NUC SBC
* The Intel NUC SBC (main CPU board) power button is located on the front-right corner of the board. By default, this must be pressed briefly to initiate a boot-up of the NUC. It can be reached through the right-side venting holes of the torso shelling using the included hex driver. 
* The robot can be configured to automatically power on the NUC when the main power is applied by going into the BIOS (F2 key at POST) of the NUC and configuring:
 `Advanced Options > Power > After Power Failure: Power On`
* [Intel NUC BIOS Glossary.](http://download.intel.com/support/motherboards/desktop/sb/biosglossary_nuc_v02.pdf)

