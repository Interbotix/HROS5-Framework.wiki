# Overview of ps3_demo

* [ps3_demo project](https://github.com/Interbotix/HROS5-Framework/tree/master/Linux/project/ps3_demo)

This project allows the use of a Sony PS3 SixAxis Bluetooth gamepad to control basic functions of the robot. Please note, this is an experimental program which does not have state-tracking enabled, so it is possible to damage the robot if you are not careful with the controls (ie: attempt walking while sitting). This will be fixed next release.

# Getting Started

### Bluetooth & ps3_demo dependencies: 

`$ sudo apt-get install bluez-utils bluez-compat bluez-hcidump libusb-dev libbluetooth-dev joystick`

### Pairing the SixAxis controller to your Robot
The SixAxis must first be paired to the robot prior to use. We use a simple program called sixpair that is available inside the `project/ps3_demo/sixpair` folder.

1. Connect the controller to a USB port.
2. Run sixpair `$ sudo ./sixpair`
3. sixpair will echo:
`Current Bluetooth master: xx:xx:xx:xx:xx:xx`
`Setting master bd_addr to xx:xx:xx:xx:xx:xx`
4. Disconnect the USB cable

Note: The included sixpair folder should have a compiled copy ready to run on Ubuntu-64, however if you need to compile it on another OS or have any issues with it, it can be re-compiled with: `$ gcc -o sixpair sixpair.c -lusb`

### Compiling ps3_demo
The Makefile for ps3_demo is found here: 

`HROS5-Framework/Linux/project/ps3_demo` 

To compile ps3_demo: `make all`

### Starting ps3_demo
1. Make sure the robot is in a sitting position, squatting on its haunches. This is the sitting position found in rme motion page 15. Arms should be free-moving and not caught on cables or surroundings. 
2. Make sure to disconnect the USB cable from the Sixaxis and Robot prior to trying to connect.
3. To start the demo, execute the start_ps3_demo script. This will move the robot into the sitting position and await for a connection with the Sixaxis before continuing.
4. Press the PS button on the Sixaxis controller. All 4 LEDs should blink rapidly until connection is made to the robot. Upon connection the Sixaxis will vibrate once and then assign a single LED to indicate channel. Press the PS button again to toggle standby mode, when in standby the robot will not respond to commands and all 4 LEDs will sequentially light up indicating standby. DO NOT set down the controller before putting it into standby mode.
5. Refer to button mappings and controls section for assignments. 

# Sixaxis controller button mapping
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
* To walk the robot, press '**Triangle**' to go to Walk Ready, and then press '**D-Pad Up**'


# References
* <https://help.ubuntu.com/community/Sixaxis>
