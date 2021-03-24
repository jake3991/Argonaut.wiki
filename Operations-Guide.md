This document serves as guide to using the platform in the field. Please note that "item N" refers to the attached refernce image. 


# Pre-deployment checklist:
This checklist is to be completed before the BlueROV is placed in the water. This checklist is to be completed by exactly two people. One person checking the unit, with another verifying the others' work. A printable version can be found [here.](https://github.com/jake3991/Argonaut/blob/master/images/BlueROV%20Pre%20Deployment%20Checklist.pdf)

1. Verify power supply is in the OFF position (rotated counter clockwise) and batteries are not plugged in
2. Check the following
    * All thrusters are properly attached
    * The forward end of each bottle, ensure that it is tightly closed
    * All bottles are properly attached to the frame
    * All bolts are tight around the frame
    * Skids are free of damage
    * All sensor mountings are tight
    * Lifting sling is properly attached
    * All cable penetrators are tight and vent seals have both O-rings
    * Tether is properly mounted to frame
3. Check battery voltage, recommended starting voltage is anywhere above 15 volts. 
4. Proceed with “unit startup procedure”
5. Check main bottle seal and main bottle vent, item #1
6. Check main battery bottle seal and vent, item #2
7. Check navigation bottle seal and vent, item #3
8. Check navigation battery bottle seal and vent, item #5
9. Verify deployment area to be free of underwater obstructions
1. Deploy the unit
1. Complete mission, recover 
1. Perform a fresh water rinse before opening pressure vessels
1. Power down


# Unit startup procedure:
1. Perform visual inspection of unit. Check all o-rings, seals and vents. Ensure tether is properly secured to unit. 
2. Connect power on main bottle and seal the main battery bottle. There will be an audible tone on startup. Main battery bottle vent is shown as item 2.
3. Verify that the navigation bottle power switch is in the off position (rotated counter clockwise). Connect navigation bottle power and seal navigation battery bottle. See item 3, 4 and 5. 
4. Connect tether reel jumper line to interface box, connect interface box USB to surface computer.
5. Turn navigation bottle power switch (item 4) to the on position. You should see a small light on the Jetson and the Ethernet hub. The DVL will start pinging after about 10 seconds. 
6. SSH in to the jetson using the command, the password is 123
```
ssh rov2@192.168.2.10
```
7. Navigate to the desktop and call the start script. This shell script will set all parameters and call the roslaunch file for all sensors. You can edit this launch file in the code repo on the desktop. 
```
./start.sh
```
8. Verify clean startup, check for errors on rov2 terminal. You should hear the DVL stop, then start pinging again. 
9. Call the launch file on the surface computer. 
10. Complete pre-deployment checklist and deploy the unit. 



![](https://github.com/jake3991/Argonaut/blob/master/images/diagram.png)