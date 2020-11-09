# Setup

There are a few things needed to get the Navigation code working as of November 2019:

 - ROS Kinetic or Melodic (Other versions are of unknown support, it is assumed either is already installed)
 - Autoware (A quick rundown of installation will be done)

## Autoware Install

**First open a terminal and enter the following commands:**

    sudo apt update
  **Install dependencies**
  For CUR_ROS_DISTRO replace with `kinetic` if ROS Kinetic is installed, `melodic` for ROS Melodic.

    `sudo apt install -y python-catkin-pkg python-rosdep ros-CUR_ROS_DISTRO-catkin`

You will see CUR_ROS_DISTRO popup again.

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
    rosdep install -y --from-paths src --ignore-src --rosdistro CUR_ROS_DISTRO --os=ubuntu:xenial

**Adding to ROS source list**

    sudo sh -c “echo http://packages.ros.org/ros/ubuntu xenial main” > /etc/apt/sources.list.d/ros_latest.list
If this causes issue, instead try:

 1.  `sudo gedit /etc/apt/sources.list.d/ros_latest.list`
 2. Add:  `deb http://packages.ros.org/ros/ubuntu xenial main`

 **Adding keys**

    sudo apt key adv --keyserver ha.pool.sks_keyservers.net --recv-keys C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654 
**Various commands to finally update, and build Autoware**

    sudo apt update
    sudo apt install python3-colcon-common-extensions
    sudo apt-get update
    source /opt/ros/kinetic/setup.bash
    cd /autoware/ros
    ./colcon_release

