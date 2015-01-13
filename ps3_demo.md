## Overview of ps3_demo

* [ps3_demo project](https://github.com/Interbotix/HROS5-Framework/tree/master/Linux/project/ps3_demo)

This project allows the use of a Sony PS3 SixAxis Bluetooth gamepad to control basic functions of the robot. Please note, this is an experimental program which does not have state-tracking enabled, so it is possible to damage the robot if you are not careful with the controls (ie: attempt walking while sitting). This will be fixed next release.

### Bluetooth & ps3_demo dependencies: 

`sudo apt-get install bluez-utils bluez-compat bluez-hcidump libusb-dev libbluetooth-dev joystick`

# Getting Started

### Pairing the SixAxis controller to your Robot
The SixAxis must first be paired to the robot prior to use. We use a simple program called sixpair that is available inside the `project/ps3_demo/sixpair` folder.

1. Connect the controller to a USB port.
2. Run sixpair `$ sudo ./sixpair`
3. sixpair will echo:
`Current Bluetooth master: xx:xx:xx:xx:xx:xx`
`Setting master bd_addr to xx:xx:xx:xx:xx:xx`
4. Disconnect the USB cable