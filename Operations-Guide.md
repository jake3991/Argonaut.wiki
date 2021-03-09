This document serves as guide to using the platform in the field. 

Power up the platform:
1. Perform visual inspection of unit. Check all o-rings, seals and vents. Ensure tehter is properly secured to unit. 
2. Connect power on main bottle and seal the main battery bottle. There will be an audible tone on startup. See checklist 1.
3. Connect navigation bottle power and seal navigation battery bottle. See checklist 1. 
4. Connect tether reel jumper line to interface box, connect interface box USB to surface computer.
5. Turn navigation bottle power switch to the on position. You should see a small light on the Jetson and the ethernet hub. The DVL will start pinging after about 10 seconds. 
6. SSH in to the jetson using the command, the password is 123
```
ssh rov2@192.168.2.1
```
7. Navigate the the desktop and call the start script. This shell script will set all parameters and call the roslaunch file for all sensors. You can edit this launch file in the code repo on the desktop. 
```
./start.sh
```
8. Verify clean startup, check for errors on rov2 terminal. You should hear the DVL stop, then start pinging again. 
9. Call the launch file on the surface computer. 
10. Complete checklist 1 and deploy the unit. 