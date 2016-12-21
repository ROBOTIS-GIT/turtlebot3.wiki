# Install packages related **SLAM and Navigation**
```
sudo apt-get install ros-kinetic-gmapping
sudo apt-get install ros-kinetic-navigation
sudo apt-get install ros-kinetic-joy
sudo apt-get install ros-kinetic-tf
sudo apt-get install ros-kinetic-diagnostic*
sudo apt-get install ros-kinetic-openni2-camera ros-kinetic-openni2-launch 
sudo apt-get install ros-kinetic-astra-camera ros-kinetic-astra-launch
sudo apt-get install ros-kinetic-depthimage-to-laserscan
sudo apt-get install ros-kinetic-turtlebot-teleop
```

# Install packages related **sensors**

## Hokuyo LRF

```
sudo apt-get install ros-kinetic-laser*
cs
git clone https://github.com/ros-perception/laser_proc.git
git clone https://github.com/ros-drivers/urg_c.git
git clone https://github.com/ros-drivers/urg_node.git
cm
```

## uvc_camera_node
```
sudo apt-get install libv4l-dev
cs
git clone https://github.com/ktossell/camera_umd.git
cm

rosrun uvc_camera uvc_camera_node
rqt_image_view
```

## RPLIDAR A1 and A2
```
sudo apt-get install ros-kinetic-rplidar-ros

sudo chmod a+rw /dev/ttyUSB0
roslaunch rplidar_ros rplidar.launch
```

# Run the Turtlebot3 nodes

## Turtlebot3 on PC (SLAM)
```
roscore
roslaunch turtlebot3_node turtlebot3_node.launch --screen
roslaunch turtlebot3_slam turtlebot3_slam.launch
rosrun rviz rviz -d `rospack find turtlebot3_slam`/rviz/turtlebot3_slam.rviz
roslaunch turtlebot3_node keyboard_teleop.launch

rosrun map_server map_saver
```

## Teleop
```
roslaunch teleop_twist_joy teleop.launch
rosrun turtlesim turtle_teleop_key turtle1/cmd_vel:=/cmd_vel
```
## Turtlebot3 on PC (Navigation)
```
roscore
roslaunch turtlebot3_node turtlebot3_node.launch --screen
roslaunch turtlebot3_navigation turtlebot3_navigation.launch
rosrun rviz rviz -d `rospack find turtlebot3_navigation`/rviz/turtlebot3_nav.rviz
```

## Turtlebot3 with rplidar on SBC
```
ssh oroca@192.168.x.x
sudo chmod a+rw /dev/ttyUSB0
rosrun turtlebot3_diff_driver turtlebot3_diff_driver_node
sudo chmod a+rw /dev/ttyUSB1
roslaunch rplidar_ros rplidar.launch
rosrun raspicam raspicam_node
```

## Turtlebot3 with astra on SBC
```
ssh oroca@192.168.x.x
sudo chmod a+rw /dev/ttyUSB0
rosrun turtlebot3_diff_driver turtlebot3_diff_driver_node
roslaunch astra_launch astra.launch
rosrun depthimage_to_laserscan depthimage_to_laserscan image:=/camera/depth/image_raw _output_frame_id:=/base_scan
```

## Turtlebot3 with xtion on SBC
```
ssh oroca@192.168.x.x
sudo chmod a+rw /dev/ttyUSB0
rosrun turtlebot3_diff_driver turtlebot3_diff_driver_node
roslaunch openni2_launch openni2.launch
rosrun depthimage_to_laserscan depthimage_to_laserscan image:=/camera/depth/image_raw _output_frame_id:=/base_scan
```

## Turtlebot3 with UTM-30LX-EW on SBC
```
IP Address 192.168.0.15
Subnet Mask 255.255.255.0
Default Gateway 192.168.0.1
```

```
sudo chmod a+rw /dev/ttyUSB0
rosrun turtlebot3_diff_driver turtlebot3_diff_driver_node
sudo chmod a+rw /dev/ttyACM0
rosrun urg_node urg_node _ip_address:=192.168.0.10 _frame_id:=/base_scan
```

## etc.
```
sudo vim /etc/network/interfaces
iface lo inet loopback

auto wlan0
iface wlan0 inet static
wpa-ssid ?
wpa-psk ?
```

## Turtlebot3 4WD on PC
```
roscore
roslaunch turtlebot3_node turtlebot3_node.launch --screen
roslaunch teleop_multi_twist_joy teleop.launch
```

## Turtlebot3 4WD on SBC
```
ssh oroca@192.168.x.x
sudo chmod a+rw /dev/ttyUSB0
rosrun dynamixel_controller_4wd_omni dynamixel_controller_4wd_omni_node
roslaunch turtlebot3_node turtlebot3_node.launch --screen
```
