# Install packages related **navigation**
```
sudo apt-get install ros-kinetic-navigation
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