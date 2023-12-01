# Configuration

## BlueROV2

### Jetson Nano Version 
- Jetson nano 4Gb Version 
- JetPack 4.6.1 includes [L4T 32.7.1]
- Cuda 10.2

- Zed Camera 2
- [ZED SDK for JetPack 4.6.X (L4T 32.7)](https://download.stereolabs.com/zedsdk/4.0/l4t32.7/jetsons)4.0

### USB devices 
There are three USB devices onboard the robot. VN100-IMU, KVH-1760-FOG and Rowe-DVL. Do not refer to these sensor's USB ports in the standard way (/dev/ttyUSB...) instead run the following command:
```
ll /dev/serial/by-id/
```
The output will be mappings from serial device file (/dev/ttyUSB...) to unique device IDs. When you configure sensor drivers, use these device IDs in place of serial ports such as "/dev/ttyUSB0." This creates consistency across reboots for USB-device indexing.   


### Disable camera

ssh to `pi@192.168.2.2` and comment the following line in `companion/.companion.rc`.

```
sudo -H -u pi screen -dm -S video $COMPANION_DIR/tools/streamer.py
```

## Topside

### IP addresses

- Computer: `192.168.2.1`
- BlueROV2 Rasberry PI: `192.168.2.2` user:password: pi:companion
- BlueROV2 Jetson Nano: `192.168.2.10` user:password: rov2:123
- Oculus M750d: `192.168.2.3`
- Oculus M120d: `192.168.2.4`

Set the Jetson-nano to have a static IP address using the following commands: 
- Create a ethernet static connection file (Most common ethernet connection name is eth0):
```
cd ~/../../etc/network/interfaces.d
sudo gedit eth0
```
- Copy and paste this text in file:
```
auto eth0
iface eth0 inet static
	address 10.42.0.8           # IP address you want to assign the Jetson
	netmask 255.255.255.0
	broadcast 10.42.0.255
 	gateway 10.42.0.1            # IP address from your desktop computer (Make sure both computers have same subnet)
```
- Reboot Jetson
- If you want Desktop computer to share internet connection with Jetson: 
  - Create a new ethernet connection on desktop. In IP4 settings enable "share with other devices".

### Chrony time sync
We use chrony to keep the surface machine and jetson clocks synced. You will find the config files in the following location https://github.com/jake3991/Argonaut/tree/master/bluerov_launch/chrony_config. 

Chrony config files are stored in the following directory. 
```
/etc/chrony/chrony.conf 
```

Some helpful commands
 
restart chrony
```
systemctl restart chrony
```

Check chrony status (on jetson)
```
chronyc sourcestats -v
```


### QGroundControl
- Note that we use an older version of Qground control, Companion and ArduSub due to a bug creating a safety issue in depth hold mode. We use the following software versions
    - Companion 17
    - QGroundcontrol 3.5.2
    - ArduSub <FILL IN>

- In General, disable auto connect to UDP and add two UDP Comm Links on ports 14550 and 14551.
    - Use 14551 with ROS as the messages are directed to 14551 (see [mavproxy.sh](./bluerov_launch/scripts/mavproxy.sh)).
    - Use 14550 without ROS.

- Calibrate joystick.
  - [b0]/[b1]: arm/disarm
  - [b8]/[b3]: gain inc/dec
  - [a1]/[a0]/[a5]/[a2]: x/y/z/yaw
  - [a3]/[a4]: x/yaw cruise control

```
[b6] [b7]                     [b10]                  |
                                                     |
      [a1 + ]                  [b8]          [a4+|-] | [b11]
[a0 -][a2-|+][a0 +]        [b2]    [b9]              | [a5 u+]
      [a1 - ]                  [b3]          [a3+|-] | [b5]
                                                     |
[b0] [b1]                     [b4]                   |
```

### Set salinity

For pressure sensor, the salinity can be configured in the launch file. But currently for DVL, configure the salinity by running

```
rosrun rti_dvl minicom.sh

# Type
STOP<ENTER>
CWS 0 => fresh 35 => salt <ENTER>
START<ENTER>
```
