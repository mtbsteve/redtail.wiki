# Introduction
This chapter describes step by step testing instructions for the TX2, drone, ROS, DNN models. Please carefully go through each step in order to ensure proper function. 

Ensure that the drone, the TX2 and all sensors are setup as described in the introduction. Then validate that the drone flies properly in STABILIZE, LOITER and other flight modes. Test the flow sensor and Lidar sensor are working correctly in flight as described in the respective Arducopter wiki pages.

# Testing of the Drone - TX2 Setup
## Testing of the ZED Camera Setup
Connect the ZED to the USB3 port. Run the tests as described in the Stereolabs [installation](https://www.stereolabs.com/docs/getting-started/) guide.
When the examples run fine, proceed with testing the ZED ROS wrapper as described [here](https://www.stereolabs.com/docs/ros/). The ZED ROS wrapper should be already installed if you followed the Redtail setup script as described on the first page of this wiki.

## Verify apsync Installation
To verify the correct apsync installation and operation, please follow the test script [here](https://github.com/mtbsteve/companion/blob/master/Nvidia_JTX2_JP42/Ubuntu/TX2-testing.txt). Then proceed to the next step.

## ROS Node Testing
### ZED ROS Image Node
Open a terminal window on the TX2 and enter:
```
export ROS_IP=10.0.1.128
roslaunch zed_wrapper zed.launch
```
Then open a terminal window on your host PC as well as on the TX2 and run `rviz` in each window in order to verify the communication between the two computers and the correct visualization of the different ZED image nodes. Make sure that you have set 
```
$ export ROS_MASTER_URI=http://10.0.1.128:11311 #the TX2 IP address should be 10.0.1.128 if you are using apsync
$ export ROS_IP=10.0.1.xxx # enter here the IP of your host PC to find out, use ifconfig
```
on the host PC as described also in the installation instructions. Select different zed image nodes. Also, activate the zed_node/pose and verify that the direction of the ZED camera is displayed correctly in the rviz main window.

### Testing of the GSCAM Image node with ZED
Start gscam as follows:
```
rosrun gscam gscam _gscam_config:="v4l2src device=/dev/video0 video/x-raw, width=3840, height=1080 ! videocrop top=0 left=0 right=1920 bottom=0 ! videoconvert"
```
Then start rviz in another terminal window of the TX2. Select the `/camera/image_raw` topic and you should get the unrectified  image of the left side ZED camera displayed. The camera node (gscam) publishes to the `/camera/image_raw` topic using the standard ROS Image message. This is the master source which provides information to other nodes like the TrailNet DNN, and obstacle avoidance.

To test UDP streaming, try in a terminal window on the TX2:
```
gst-launch-1.0 v4l2src device=/dev/video0 ! video/x-raw, width=3840, height=1080 ! videocrop top=0 left=0 right=1920 bottom=0 ! videoconvert ! omxh264enc ! video/x-h264, stream-format=byte-stream ! h264parse ! rtph264pay ! udpsink host=10.0.1.111 port=5600
```
You should see the image of the left ZED camera being displayed in QGroundcontrol on your host PC.

> Note: for an unknown reason to me, it is not possible to stream gscam via udp in this setup nor by using 2 sinks (UDP H.264 streaming + ROS topic) in parallel. To be further investigated. 

### Testing of MAVROS and communication between drone, TX2 and Arducopter

## Testing of the DNN nodes 
