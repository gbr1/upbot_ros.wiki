# 1. Create a Development Environment
1. Go to [AWS RoboMaker](https://console.aws.amazon.com/robomaker).
2. Check if your **region** is correct.
3. Click on "**Development environments**"
4. Click on **Create environment**
5. Give a **name** to the environment (e.g. _upbot-env_)
6. Choose an **instance type**, default is m4.large
7. Select **VPC** and **Subnets**
8. Press on **Create**

# 2. Setup your environment

1. Click on your environment (e.g. _upbot-env_) and then press to **Open environment**, Cloud9 will open
2. You need to create a **ROS workspace** so in terminal tab type:<br>
    `$ mkdir -p upbot_ws/src`<br>
3. Now you need to **install dependencies for Intel Realsense D435 ROS package**.  Follow [this](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages) guide referencing Ubuntu 16.04 and install all packages.
4. Install upboard-extras:<br>
    `$ sudo add-apt-repository ppa:ubilinux/up`<br>
    `$ sudo apt-get update`<br>
    `$ sudo apt-get install upboard-extras`<br>
    `$ sudo usermod -a -G gpio ${USER}`<br>
    `$ sudo usermod -a -G leds ${USER}`<br>
    `$ sudo usermod -a -G i2c ${USER}`<br>
    `$ sudo usermod -a -G spi ${USER}`<br>
    `$ sudo usermod -a -G dialout ${USER}`<br>
    `$ sudo reboot`<br>
5. You need to install **MRAA**, too.  Just type:<br>
    `$ sudo add-apt-repository ppa:mraa/mraa`<br>
    `$ sudo apt-get update`<br>
    `$ sudo apt-get install mraa-tools mraa-examples libmraa1 libmraa-dev libupm-dev libupm1 upm-examples`<br>
    `$ sudo apt-get install python-mraa python3-mraa node-mraa libmraa-java`<br>

# 3. Clone repositories
1. In terminal tab type:<br>
    `$ cd upbot_ws/src`<br>

2. Now type:<br>
    `$ git clone https://github.com/gbr1/upbot_ros.git`<br>
    `$ git clone https://github.com/gbr1/upboard_ros.git`<br>
    `$ git clone https://github.com/gbr1/erwhi-hedgehog-ros.git`<br>
    `$ git clone https://github.com/gbr1/sengi_ros.git`<br>
    `$ git clone https://github.com/gbr1/bosch_imu_driver.git`<br>
    `$ git clone https://github.com/intel-ros/realsense.git`<br>
    `$ git clone https://github.com/pal-robotics/ddynamic_reconfigure.git`<br>
3. Checkout Realsense ROS 2.2.5:<br>
    `$ cd realsense`<br>
    `$ git checkout tags/2.2.5`<br>
    `$ cd ..`<br>

# 4. Build UPbot workspace
1. **update** ros dependencies typing:<br>
    `$ cd ..`<br>
    `$ rosdep update`<br>

2. **install all dependencies** required to build Erwhi workspace:<br>
    `$ rosdep install --from-paths src --ignore-src -r -y`<br>

3. build:<br>
    `$ colcon build`<br>

4. source environment:<br>
    `$ source install/setup.sh`<br>

# 5. Bundle and copy to S3
1. Type:<br>
    `$ colcon bundle`<br>
    `$ aws s3 cp bundle/output.tar s3://bucket-source/upbot.tar`<br>

**NOTE:** edit bucket-source with your bucket name