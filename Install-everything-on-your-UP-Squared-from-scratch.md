## 1. Install Ubuntu 16.04
Follow this guide: [official UP guide for Ubuntu installation](https://wiki.up-community.org/Ubuntu#Ubuntu_16.04_installation_and_configuration)
## 2. Install UPboard kernel
Follow this guide: [official UP guide for UPboard kernel installation](https://wiki.up-community.org/Ubuntu#Install_Ubuntu_kernel_4.15.0_for_UP_from_PPA_on_Ubuntu_16.04)
## 3. Install UPboard extras
Follow this guide: [official UP guide for UPboard extras installation](https://wiki.up-community.org/Ubuntu#Enable_the_HAT_functionality_from_userspace)
## 4. Install MRAA libraries
Open terminal and type:<br>
`$ sudo add-apt-repository ppa:mraa/mraa`<br>
`$ sudo apt-get update`<br>
`$ sudo apt-get install mraa-tools mraa-examples libmraa1 libmraa-dev libupm-dev libupm1 upm-examples`<br>
`$ sudo apt-get install python-mraa python3-mraa node-mraa libmraa-java`<br>

## 5. Install ROS Kinetic Kame
Follow this guide: [official ROS Kinetic Kame installation](http://wiki.ros.org/kinetic/Installation/Ubuntu)
<br>
Then:<br>
`$ mkdir -p ~/catkin_ws/src`<br>
`$ cd ..`<br>
`$ catkin_make`<br>
`$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc`<br>
`$ source ~/.bashrc`<br>

## 6. Install Realsense SDK
Open terminal and type:<br>
`$ sudo apt-get install linux-headers-4.15.0-37-generic`<br>
`$ sudo ln -s /usr/src/linux-headers-4.15.0-37-generic/ /lib/modules/4.15.0-37-generic/build`<br>
Then follow steps in this guide: [official Intel Realsense guide](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages)

## 7. Test Realsense with ROS
Open terminal and type:<br>
`$ cd ~/catkin_ws/src/`<br>
`$ git clone https://github.com/intel-ros/realsense.git`<br>
`$ cd ..`<br>
`$ rosdep update`<br>
`$ rosdep install --from-paths src --ignore-src -r -y`<br>
`$ catkin_make -DCATKIN_ENABLE_TESTING=False -DCMAKE_BUILD_TYPE=Release`<br>
`$ catkin_make install`<br>
Test typing:<br>
`$ roslaunch realsense2_camera rs_camera.launch`<br>

## 8. Install OpenVINO
Follow this page to install OpenVINO: [NCS2 get started](https://software.intel.com/en-us/articles/get-started-with-neural-compute-stick)<br>
**NOTE:** install OpenVINO in `/opt/intel`<br>
Then type in terminal:<br>
`$ echo "source /opt/intel/openvino/bin/setupvars.sh" >> ~/.bashrc`<br>
`$ source ~/.bashrc`

## 9. Test OpenVINO with ROS
Open terminal and type:<br>
`$ cd ~/catkin_ws/src`<br>
`$ git clone https://github.com/gbr1/ros_openvino.git`<br>
`$ cd ..`<br>
`$ catkin_make`<br>
`$ catkin_make install`<br>
With Realsense connected:<br>
`$ roslaunch ros_openvino myriad_demo_realsense.launch`<br>

## 10. Test UP Squared leds with ROS
Open terminal and type:<br>
`$ cd ~/catkin_ws/src`<br>
`$ git clone https://github.com/gbr1/upboard_ros.git`<br>
`$ cd ..`<br>
`$ catkin_make`<br>
`$ catkin_make install`<br>
`$ roslaunch upboard_ros led_test.launch`<br>
<br>
<br>