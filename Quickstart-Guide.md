Please read through the [[Hardware Overview]] before attempting this QuickStart Guide.

### Initial Power On & Test

1. Position Robot into neutral sitting position, shown here. Ensure main power switch is in off position.
2. Tethered power can be supplied to the robot via the included 12v 10amp power supply + Barrel Jack to Female Deans T-Connector adapter. The Female Deans T-Connector should connect to the Male Deans T-Connector Main Power input coming off the rear torso of the robot.
3. Connect HDMI Monitor to Mini-HDMI port on rear of the Intel NUC using supplied 'HDMI to Mini-HDMI' Cable.
4. Connect USB Keyboard & Mouse to 2x USB 3.0 Ports on the rear of the Intel NUC.
5. Connect Ethernet Cable to Gigabit Ethernet port on the rear of the Intel NUC.
6. Flip the main power switch forward, in the on position.
7. Power on the Intel NUC using power button on Front-Right corner of board. This step may be skipped if NUC BIOS has power options configured correctly to Power-On automatically upon power input.
8. Ensure robot POSTs, boots into Ubuntu Desktop. 
9. Login-

Username: robot
pw: robot1

We recommend changing your password immediately for security purposes.


### Test

`$ sudo apt-get install bluez-utils bluez-compat bluez-hcidump libusb-dev libbluetooth-dev joystick`

### Test2
