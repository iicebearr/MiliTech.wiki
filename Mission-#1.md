# Tasks
* Installation of Ubuntu 20.04
* Installation of ROS1 Noetic
* Installation of the compatible Gazebo Version for ROS1 Noetic
* Gazebo Simulation of TurtleBot3 Burger

## 1. Ubuntu 20.04
[Install Ubuntu on a external SSD](https://github.com/iicebearr/UbuntuSetup/wiki)
![Screenshot from 2023-06-29 14-21-55](https://github.com/iicebearr/MiliTech/assets/89824265/89bf0184-4533-4fc7-b46f-2b5ec07d4132)

## 2. ROS1 Noetic
### 2.1 Installation of ROS Noetic
Reference: [Ubuntu install of ROS Noetic](https://wiki.ros.org/noetic/Installation/Ubuntu)

Set up your computer to accept software from packages.ros.org:

    sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

Set up your keys:

    sudo apt install curl # if you haven't already installed curl
    curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -

Make sure your Debian package index is up-to-date:

    sudo apt update

Install ROS (Desktop-Full Install: Everything in Desktop plus 2D/3D simulators and 2D/3D perception packages):

    sudo apt install ros-noetic-desktop-full

Set up the environment. This script should be sourced in every bash terminal you use ROS in:

    source /opt/ros/noetic/setup.bash

This can be done automatically by these commands:
  
    echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
    source ~/.bashrc

To install dependencies for building ROS packages, run:

    sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential

Before you can use many ROS tools, you will need to initialize `rosdep`:

    sudo apt install python3-rosdep
    sudo rosdep init
    rosdep update

### 2.2 Install Dependent ROS Packages & TurtleBot3 Packages
Reference: [ROBOTIS e-Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/quick-start/)

Install dependent ROS packages:

    sudo apt-get install ros-noetic-joy ros-noetic-teleop-twist-joy \
    ros-noetic-teleop-twist-keyboard ros-noetic-laser-proc \
    ros-noetic-rgbd-launch ros-noetic-rosserial-arduino \
    ros-noetic-rosserial-python ros-noetic-rosserial-client \
    ros-noetic-rosserial-msgs ros-noetic-amcl ros-noetic-map-server \
    ros-noetic-move-base ros-noetic-urdf ros-noetic-xacro \
    ros-noetic-compressed-image-transport ros-noetic-rqt* ros-noetic-rviz \
    ros-noetic-gmapping ros-noetic-navigation ros-noetic-interactive-markers


Install TurtleBot3 packages:

    sudo apt install ros-noetic-dynamixel-sdk
    sudo apt install ros-noetic-turtlebot3-msgs
    sudo apt install ros-noetic-turtlebot3-gazebo
    sudo apt install ros-noetic-turtlebot3

## 3. Gazebo Citadel
### 3.1 Recommended Gazebo Version
The recommended version of Gazebo for ROS Noetic is Citadel according to [this article](https://gazebosim.org/docs/garden/ros_installation#ros-1-noetic).

### 3.2 Installation of Gazebo Citadel
Reference: [Binary Installation of Gazebo Citadel](https://gazebosim.org/docs/citadel/install_ubuntu)

First, install some necessary tools:

    sudo apt-get update
    sudo apt-get install lsb-release wget gnupg

Then install Ignition Citadel:

    sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
    wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
    sudo apt-get update
    sudo apt-get install ignition-citadel

## 4. TurtleBot3 Gazebo Simulation
Reference: [ROBOTIS e-Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/simulation/#gazebo-simulation)

### 4.1 Install Simulation Package

    mkdir -p ~/catkin_ws/src
    cd ~/catkin_ws/src/
    git clone -b noetic-devel https://github.com/ROBOTIS-GIT/turtlebot3_simulations.git
    cd ~/catkin_ws && catkin_make

### 4.2 TurtleBot3 Models
Three TurtleBot3 models are available (Burger / Waffle / Waffle Pi):
![Screenshot from 2023-06-29 15-14-16](https://github.com/iicebearr/MiliTech/assets/89824265/0200dfcf-964a-42a4-bf6f-24715c9be750)

    export TURTLEBOT3_MODEL=burger

![Screenshot from 2023-06-29 15-15-12](https://github.com/iicebearr/MiliTech/assets/89824265/53e1bd18-ddaf-4f03-af14-3dee98387847)

    export TURTLEBOT3_MODEL=waffle

![Screenshot from 2023-06-29 15-16-10](https://github.com/iicebearr/MiliTech/assets/89824265/a9781580-1d11-498b-a0fc-903314ed2366)

    export TURTLEBOT3_MODEL=waffle_pi

### 4.3 Gazebo Simulation Environments
Three simulation environments are prepared for TurtleBot3 (Empty World / Turtlebot3 World / Turtlebot3 House)

    roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch

![Screenshot from 2023-06-29 15-11-46](https://github.com/iicebearr/MiliTech/assets/89824265/00a834e5-f918-44d7-a291-d8e2fea1a895)

    roslaunch turtlebot3_gazebo turtlebot3_world.launch

![Screenshot from 2023-06-29 15-10-13](https://github.com/iicebearr/MiliTech/assets/89824265/381287cf-0f0d-43a9-b9ef-23b6140d3889)

    roslaunch turtlebot3_gazebo turtlebot3_house.launch

### 4.4 Launch Gazebo Simulation
A Gazebo simulation can be launched by first selecting the Turtlebot model and then launching the simulation in one of the three environments. For example:

    export TURTLEBOT3_MODEL=burger
    roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch
