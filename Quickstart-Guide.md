# Overview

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



### Initial Power On & Test

1. Position Robot into neutral sitting position, shown here.
2. Use Y-Splitter Cable



### Test

`$ sudo apt-get install bluez-utils bluez-compat bluez-hcidump libusb-dev libbluetooth-dev joystick`

### Test2
saddasddddddddddddddddddddddddddddddddddddddddddddddda

### Compiling ps3_demo
The Makefile for ps3_demo is found here: 

`HROS5-Framework/Linux/project/ps3_demo` 

To compile ps3_demo: `make all`

### ps3_demo walkthrough

Note: It is highly recommended that you have a 2nd person 'spot' the robot while you are getting accustomed to it, and especially during your initial power on and testing.

1. Make sure the robot is in a sitting position, squatting on its haunches. This is the sitting position found in rme motion page 15. Arms should be free-moving and not caught on cables or surroundings. 
2. Make sure to disconnect the USB cable from the Sixaxis and Robot prior to trying to connect.
3. To start the demo, execute the start_ps3_demo script. `& sudo ./start_ps3_demo` This will move the robot into the sitting position and await for a connection with the Sixaxis before continuing.
4. Press the PS button on the Sixaxis controller. All 4 LEDs should blink rapidly until connection is made to the robot. Upon connection the Sixaxis will vibrate once and then assign a single LED to indicate channel. Press the PS button again to toggle standby mode, when in standby the robot will not respond to commands and all 4 LEDs will sequentially light up indicating standby. DO NOT set down the controller before putting it into standby mode.
5. From the robot's sitting position, press Triangle to move the robot into Walk Ready.
6. Once in Walk Ready position, use the Right Joystick to test head movement. If the head is colliding with any of the frame or 3D shell components, you may need to adjust the CW/CCW Angle limits of the head servos using the `dxl_monitor` utility.
7. Press R1 to initiate an Action Page Play. When this completes, the robot will be in the standing position. Press Triangle to go back to Walk Ready. 
8. From Walk Ready, press 'D-Pad Up' to turn the Walking Cycle On. The robot should be taking steps in place, moving forward very slightly. If the robot is not stably walking in place, press 'D-Pad Down' to stop the Walking Cycle immediately. 
9. With the Walk Cycle turned on, very slowly push the Right Joystick forward to walk the robot forward. Slowly bring the joystick back to center. Slowly push the Right Joystick Left to test turning. Return to center and press 'D-Pad Down' to stop the Walking Cycle.
10. Press the 'X' button to sit the robot down.
11. Run `$ sudo ./stop_ps3_demo` to end the demo.

# Sixaxis controller mapping
* Cross - Sit
* Triangle - Walk Ready Mode/Stand
* PS Button - Toggle Standby
* D-Pad Up - Turn Walking Cycle On
* D-Pad Down - Turn Walking Cycle Off
* Square, Circle, R1, R2, L1, L2 - Various motion pages
* Start, Select, D-Pad Left, D-Pad Right - Unassigned
* Left Joystick - Head movement (when in Walk Ready Mode)
* Right Joystick - Walk forward/back/left/right

## Control Tips & Tricks 
* The Robot should always be in a sitting/squatting position before starting demo. Demo will start and move robot into sitting position.
* Once in the sitting position, Triangle will bring the robot to the Walk Ready/Standing position. DO NOT attempt any action or walking cycle toggle while in the sitting position, as it will cause robot to abruptly stand and become unstable. This will be fixed in the next release.
* Once in Walk Ready the Left Joystick will control the Head movement of the robot. 
* From Walk Ready position, any buttons bound to an action can be pressed. The robot will return to a Standing position at the end of any action. 
* Before turning Walk Cycle On, press Triangle to go from Sitting/Standing to Walk Ready. This prevents the robot from jumping directly into a walk. 
* Triangle should be pressed every time before turning Walk Cycle On. This can be used to reset the robot to it's Walk Ready position, which is used as 'home base' for actions and walking.
* To walk the robot, press Triangle to go to Walk Ready, and then press 'D-Pad Up' to turn the Walking Cycle On. 'D-Pad Down' will turn Walking Cycle Off. When Walking Cycle is On, the Left Joystick will control the movement of the robot- forward, backward, turn left, and turn right. 
* Do not rapidly move either Joystick around, as this can cause the robot to become unstable. Smooth, minor movements and adjustments make for a smoother ride. 


# References
* <https://help.ubuntu.com/community/Sixaxis>
