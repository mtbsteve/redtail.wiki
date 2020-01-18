### Introduction
Within the original Redtail project, it was required to carry a laptop with a remote connection to the TX2 to start, stop and to control the ROS nodes. With Solex [link to Google Play store](https://play.google.com/store/apps/details?id=com.fognl.solex&hl=en) and its extension toolkit Solex-CC it is easily possible to build the required extensions and menus to control the ROS nodes and to launch the drone so that a laptop is (almost) no longer required. Solex runs on Android devices. Note that Solex needs to be purchased from the Google Play store.

This repository includes the workers for the start menu, the ZED camera control and to launch the drone with the px4 controller via MAVROS.

To install, copy the workers into the Solex-CC workers directory and follow the instructions of Solex-CC.

## Start Menu Worker
This worker allows to launch and shutdown of:
- stereo_dnn_ros ap_zed_resnet18_2D_fp16 DNN (includes the zed_wrapper and the ros_rtsp streaming server)
- caffe_ros ap_zed_ros_trailnet DNN (includes the zed wrapper and ros_rtsp streaming server)
- darknet-yolo DNN (requires that either the stereo_dnn or caffe_ros node has been initiated before)
- MAVROS

In addition, you can directly shutdown the TX2.

![Start menu](https://github.com/mtbsteve/redtail/blob/master/tools/images/Screenshot_20200118-152219.png)

## Camera Worker
Camera controls are displayed on th flight screen. You can:
- start/stop video recording
- take a picture

Note that it is possible to take a picture during video recording in parallel.

![image](https://github.com/mtbsteve/redtail/blob/master/tools/images/Screenshot_20200118-153618.png)

With the image selector, you can choose between:

- The rectified video image
- Depth confidence map
- YOLO object detection and
- a Full 4 frame view of video, yolo, depth map and a color-code stereo depth map.

For the full 4 frame view the stereoDNN node must be up and running.

![image](https://github.com/mtbsteve/redtail/blob/master/tools/images/col_depth0002.jpg)