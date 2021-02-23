# Setup

There are a few things needed to get the Navigation code working as of November 2019:

 - ROS Melodic (Other versions are of unknown support, it is assumed either is already installed)
 - Autoware (A quick rundown of installation will be done)

## Autoware Install

**First open a terminal and enter the following commands:**

    sudo apt update
  **Install dependencies**
  
    `sudo apt install -y python-catkin-pkg python-rosdep ros-melodic-catkin`


**Install Python extensions**

    sudo apt install -y python3-pip python3-colcon-common-extensions python3-setuptools python3-vcstool
   *There may be an error about missing downloads, if so you may be able to ignore this command*

**Install pip setup tools**

    pip3 install -U setuptools
    
**Clone the Autoware repository**

    git clone https://github.com/autowarefoundation/autoware.git

**Switch to and update git branch**

    cd autoware
    git checkout 1.11.1
    git submodule update --init --recursive
    cd ros

**More ROS dependencies**

    rosdep update
    rosdep install -y --from-paths src --ignore-src --rosdistro melodic --os=ubuntu:bionic

There are a few items that fail to install.  This catches some of those (it isn't clear that all of these are actually necessary):
```
sudo apt install ros-cmake-modules
sudo apt install ros-melodic-grid-map
sudo apt install libglew-dev
sudo apt install python-flask libgoogle-glog-dev ros-melodic-velodyne-description ros-melodic-automotive-platform-msgs ros-melodic-velocity-controllers ros-melodic-pacmod-msgs ros-melodic-automotive-navigation-msgs ros-melodic-gscam ros-melodic-jsk-rviz-plugins ros-melodic-gps-common ros-melodic-nmea-msgs ros-melodic-velodyne-pointcloud

```

**Various commands to finally update, and build Autoware**

    sudo apt update
    sudo apt install python3-colcon-common-extensions
    sudo apt-get update
    source /opt/ros/melodic/setup.bash
    cd autoware/ros
    ./colcon_release --continue-on-error

The last time this was tried, two packages failed to build successfully (`autoware_bag_tools` and `ymc`).  Since we are only using a tiny percentage of the Autoware packages, this probably isn't a big deal.

