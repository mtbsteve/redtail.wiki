# Introduction
This project contains instructions, code and other artifacts to rebuild the Nvidia [Redtail](https://github.com/NVIDIA-AI-IOT/redtail/wiki) project with a drone running the [Arducopter](http://ardupilot.org/copter/) flight stack and the latest Nvidia Jetpack 4.2.x on a TX2. I am using a stereo camera as default since it provides a more sophisticated depth calculation compared to mono cameras as used in the original Redtail project.

This wiki will not cover the build instructions and setup for a drone since this is covered in detail in the original Redtail [wiki](https://github.com/NVIDIA-AI-IOT/redtail/wiki/Skypad-TBS-Discovery-Setup). Focus is on the changes made to make this project run on the Arducopter flightstack and on the Jetpack 4.2.x release.

## Prerequisites
In order to rebuild the project, the following components are needed:
- A Jetson TX2 and a small size carrier board, such as the Auvidia J120 to mount the TX2 on a drone
- A drone with enough thrust and size to carry all the needed hardware components, eg a [Tarot 650 frame](https://www.amazon.com/Tarot-TL65B01-Aircraft-Quadcopter-Helicopter/dp/B00O0NGT8A)
- A [Pixhawk cube](http://www.proficnc.com/) with Arducopter installed
- Needed sensors: an [optical flow sensor](http://ardupilot.org/copter/docs/common-optical-flow-sensors-landingpage.html) to navigate w/o GPS, a [Lidar](http://ardupilot.org/copter/docs/common-rangefinder-landingpage.html) ground distance sensor. I am using the original PX4Flow along with a Garmin LidarLite.
- A [ZED Stereo camera](https://www.stereolabs.com/zed/)
- A joystick eg Logitech 710
- A laptop running Ubuntu 16.04 or 18.04 is a convenient way to run GCS software like [QGroundcontrol](http://qgroundcontrol.com/) as well to control the drone using a Joystick.

> Note: I have attached a 3,6mm lens to my PX4FLOW sensor as described in the original [Nvidia Redtail](https://github.com/NVIDIA-AI-IOT/redtail/wiki/Skypad-Optional-PX4Flow-Build)  since this is providing very good results when flying in FLOWHOLD mode. Other than described in the Nvidia Redtail wiki, you need to install [this](https://github.com/mtbsteve/px4flow) firmware on the PX4FLOW sensor to run it with Arducopter.

# Setup of the TX2, ZED and Host PC
## Jetson setup
The NVIDIA Jetson platform is used to run most of the components, such as DNN inference, the controller, and video streaming. Install Jetpack 4.2.x by using the Nvidia SDKmanager. If you are using the Auvidea J120 breakout board, you need to apply some kernel patches as described [here](https://github.com/mtbsteve/redtail/tree/master/tools/install/j120_TX2_Jetpack%204.2.2_patch)

> **Important:** you need to have **apsync** installed in order to have all drone communication set up correctly. Code and instructions can be found [here](https://github.com/mtbsteve/companion/blob/master/Nvidia_JTX2_JP42/Ubuntu/1_create_base_image_tx2_JP42.txt)

The Arducopter wiki describes how to connect the Jetson with the Pixhawk [here](http://ardupilot.org/dev/docs/companion-computer-nvidia-tx2.html) and how to configure Arducopter to communicate with the TX2.

> **Do not install the TX2 image file referenced in the Arducopter wiki since its outdated.**

apsync creates a WiFi access point with both SSID and password set as `ardupilot` on the TX2. Instead of using the bulky wifi antennas supplied with the TX2 development board, you may add a small WiFi antenna to your Jetson board, such as a [ Taoglas Limited FXP522.A.07.A.001 dual channel 3dBi](https://www.digikey.ca/product-detail/en/taoglas-limited/FXP522.A.07.A.001/931-1370-ND/5120270) antenna which is very small and can lay flat on one part of your drone's surface and also is powerful enough to be able to connect to Jetson module using WiFi from several meters away.

Connect to this WiFi access point using a computer you can SSH to Jetson module from. Apsync creates an `apysync` username for Jetson and sets it as it's default login, asking you to set the password for this account during installation. It also sets the default IP address of the module to `10.0.1.128` static address. You can either use the IP address to SSH to the module or add `apsync 10.0.1.128` to your known hosts in `/etc/hosts` and use the hostname for SSH:
```bash
$ ssh apysync@10.0.1.128
```
If you are using a Tarot frame, this repo contains the 3D CAD files to build a one-axis gimbal for the ZED Stereo camera.

## Redtail Installation on TX2
To install Redtail, please follow the steps as described [here](https://github.com/mtbsteve/redtail/blob/master/ros/scripts/ardupilot_jetson_JP42_ros_install.sh).

This shell script downloads and installs all the dependencies as well as building the code for this project. Make sure that the apsync wifi access point is set up and the Jetson module has internet access through LAN cable connected to the J120 board. The script needs a small interaction such as accepting the licences and entering super user's password for installing dependencies such as ROS. This script installs all the dependencies, clones a copy of this repository, creates a Catkin workspace in `~/catkin_ws` using Python Catkin tools and build all the required codes.

In order to communicate to mavlink through mavros, make sure you have opened a UDP port in your mavlink-router. Edit `~/start_mavlink-router/mavlink-router.conf` and add the following lines at the end:
```
[UdpEndpoint to_ros]
Mode = Normal
Address = 127.0.0.1
Port = 14855
```
## Groundcontrol Station (GCS) Setup
First, install ROS on your PC. For Ubuntu 16.04 (Xenial) install ROS Kinetic Desktop. For instructions see [here](http://wiki.ros.org/kinetic/Installation/Ubuntu). For Ubuntu 18.04, install ROS Melodic Desktop, see [here](http://wiki.ros.org/melodic/Installation/Ubuntu).
Then install the required joystick driver for your ROS version (kinetic or melodic): http://wiki.ros.org/joy and test if it works as described [here](http://wiki.ros.org/joy/Tutorials/ConfiguringALinuxJoystick).
You need to set the following environment variables and add them to your `.bashrc`.
```
$ export ROS_MASTER_URI=http://10.0.1.128:11311 #the TX2 IP address should be 10.0.1.128 if you are using apsync
$ export ROS_IP=10.0.1.xxx # enter here the IP of your host PC to find out, use ifconfig
```
Start the joystick node on the host PC:

`rosrun joy joy_node _dev:=/dev/input/js0 & # check the correct address of your joystick with ls -l /dev/input`

To test if the joystick is operating correctly with ROS and communicating with the ROS master on the TX2: execute the following commands in a terminal window on the TX2:
```
roscore &
rostopic echo /joy
```
Alternatively, you can install the joystick support in a docker container as described in the original [Nvidia Redtail project](https://github.com/NVIDIA-AI-IOT/redtail/wiki/GCSSetup) on your host PC.

> **Note:** It seems that Jetpack 4.2.x has an [issue](https://github.com/ros-drivers/joystick_drivers/issues/138) with the ROS joystick drivers. I was not able to get it running. Therefore I recommend to connect the joystick to the host PC as described above.

# Modeling
The project's AI that enables autonomous navigation is based on a deep neural network (DNN) which can be trained from scratch using publicly available data. A few pre-trained DNNs are also available as a part of this project including [Trailnet, YOLO](https://github.com/NVIDIA-AI-IOT/redtail/wiki/ROS-Nodes#trailnet), and a few TensorRT stereo-DNNs for use with the ZED camera, including [NVTiny, NVsmall, resnet18 and resnet18_2D](https://github.com/NVIDIA-AI-IOT/redtail/tree/master/stereoDNN).

Please see the original Nvidia Redtail repo for a more detailed description of the different models and instructions on how to train new models.

# Testing
Thorough testing of the end2end setup is mandatory before any real flight endeavors. Follow [these steps](https://github.com/mtbsteve/redtail/wiki/Testing-of-the-Installation) to test all features. Before you start testing the Redtail code, please verify that your drone flies properly without the TX2 connected. Please refer to the Arducopter wiki on how to tune and maiden the copter. 

# Flying
Once the hardware and software setup steps are complete, it's time to take off! Follow these steps to fly the drone.
