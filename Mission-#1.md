# Tasks
* Installation of Ubuntu 20.04
* Installation of ROS1 Noetic
* Installation of the compatible Gazebo Version for ROS1 Noetic
* Gazebo Simulation of Turtlebot3 Burger

## Ubuntu 20.04
Install Ubuntu [Link](https://github.com/iicebearr/UbuntuSetup/wiki)
![Screenshot from 2023-06-29 14-21-55](https://github.com/iicebearr/MiliTech/assets/89824265/89bf0184-4533-4fc7-b46f-2b5ec07d4132)

## ROS1 Noetic
### Installation of ROS Noetic
Reference: [Ubuntu install of ROS Noetic](https://wiki.ros.org/noetic/Installation/Ubuntu)

Set up your computer to accept software from packages.ros.org.

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

Set up your keys.

    sudo apt install curl # if you haven't already installed curl
    curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -

Make sure your Debian package index is up-to-date.

    sudo apt update

Install ROS. (Desktop-Full Install: Everything in Desktop plus 2D/3D simulators and 2D/3D perception packages)

    sudo apt install ros-noetic-desktop-full

Set up the environment. This script should be sourced in every bash terminal you use ROS in.

    source /opt/ros/noetic/setup.bash

This can be done automatically by these commands.
  
    echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
    source ~/.bashrc

To install dependencies for building ROS packages, run:

    sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential

Before you can use many ROS tools, you will need to initialize `rosdep`.

    sudo apt install python3-rosdep
    sudo rosdep init
    rosdep update

### Install dependent ROS packages & turtlebot3 Packages
Reference: [ROBOTIS e-Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/)

Install dependent ROS packages.

    sudo apt-get install ros-noetic-joy ros-noetic-teleop-twist-joy \
    ros-noetic-teleop-twist-keyboard ros-noetic-laser-proc \
    ros-noetic-rgbd-launch ros-noetic-rosserial-arduino \
    ros-noetic-rosserial-python ros-noetic-rosserial-client \
    ros-noetic-rosserial-msgs ros-noetic-amcl ros-noetic-map-server \
    ros-noetic-move-base ros-noetic-urdf ros-noetic-xacro \
    ros-noetic-compressed-image-transport ros-noetic-rqt* ros-noetic-rviz \
    ros-noetic-gmapping ros-noetic-navigation ros-noetic-interactive-markers


Install Turtlebot3 packages.

    sudo apt install ros-noetic-dynamixel-sdk
    sudo apt install ros-noetic-turtlebot3-msgs
    sudo apt install ros-noetic-turtlebot3-gazebo
    sudo apt install ros-noetic-turtlebot3

## Gazebo Citadel
The recommended version of Gazebo for ROS Noetic is Citadel according to [this article](https://gazebosim.org/docs/garden/ros_installation#ros-1-noetic)

Install GZ Citadel [Link](https://gazebosim.org/docs/citadel/install_ubuntu)

## Turtlebot3 Gazebo Simulation
Gazebo Simulation [Link](https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/#gazebo-simulation)

