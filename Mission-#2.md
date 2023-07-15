# Tasks
* Check topics of TurtleBot3.
* Move Turtlebot3 in a Circular path.
* Save the values of each sensor as a CSV file.

## 1. Topics of TurtleBot3
Background: [Understanding ROS Topics](https://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

Reference: [ROBOTIS e-Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/basic_operation/#topic-monitor-2)

The topics of TurtleBot3 can be checked with `rqt` provided by ROS.

### 1.1 Launch a Gazebo simulation
First, a Gazebo simulation should be launched.

There are three TurtleBot3 models: `burger`, `waffle`, and `waffle_pi`. 

There are three simulation environments: `turtlebot3_empty_world`, `turtlebot3_world`, and `turtlebot3_house`.

![249688062-0200dfcf-964a-42a4-bf6f-24715c9be750](https://github.com/iicebearr/MiliTech/assets/89824265/8bb87b2d-9a4e-41fb-b140-9b60afdf49fc)

For example, a simulation of a TurtleBot3 Burger in an empty world can be launched by:

    export TURTLEBOT3_MODEL=burger
    roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch

### 1.2 Display Topic Monitor
Run the `rqt` with the command below in another terminal:

    rqt 

The topic monitor window can be displayed by selecting `Plugins`/`Topics`/`Topic Monitor`.

![Screenshot from 2023-06-29 15-59-16](https://github.com/iicebearr/MiliTech/assets/89824265/460e1146-802e-4ddf-aa1c-97dd32e9e725)

To monitor the value of a topic, click the checkbox on the left of each topic.

## 2. Move the TurtleBot
Reference: [ROBOTIS e-Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/basic_operation/#teleoperation-2)

There are two different ways to move the TurtleBot.
1. Use the provided package `turtlebot3_teleop`.
2. Publish data onto the topic `cmd_vel`.

### 2.1 Using `turtlebot3_teleop`
In another terminal, launch `turtlebot3_teleop_key`. Specify the model name of the TurtleBot3 used in the simulation; replace 
`${TB3_MODEL}` with `burger`, `waffle`, or `waffle_pi`:
 
    export TURTLEBOT3_MODEL=${TB3_MODEL}
    roslaunch turtlebot3_teleop turtlebot3_teleop_key.launch

With `turtlebot3_teleop_key` the TurtleBot can be moved using a keyboard. When it is launched the below instruction will appear:

    Control Your TurtleBot3!
    ---------------------------
    Moving around:    
            w
       a    s    d
            x

    w/x : increase/decrease linear velocity (Burger : ~ 0.22, Waffle and Waffle Pi : ~ 0.26)
    a/d : increase/decrease angular velocity (Burger : ~ 2.84, Waffle and Waffle Pi : ~ 1.82)

    space key, s : force stop

    CTRL-C to quit

![Screenshot from 2023-06-29 16-14-21](https://github.com/iicebearr/MiliTech/assets/89824265/6ea52a81-5ab0-458a-876e-1126a1367239)

The TurtleBot can be moved in a circular path by specifying its linear and angular velocities.

### 2.2 Publishing Data onto `cmd_vel`
Data can be published onto the topic `cmd_vel` using the message publisher, `rqt_publisher`.
Run the `rqt` with the command below in another terminal:

    rqt 

The message publisher can be displayed by selecting `plugin`/`Topics`/`Message Publisher`.


## 3. Save Sensor Values into a CSV File

I created a Node that saves the sensor values as a CSV file when the Node is shut down.

### 3.1 Create and Build a New Package

Background:
* [Creating a ROS Package](https://wiki.ros.org/ROS/Tutorials/CreatingPackage)
* [Building a ROS Package](https://wiki.ros.org/ROS/Tutorials/BuildingPackages)

To create a package `save_sensor_values`, run the following command:
  
    cd ~/catkin_ws/src
    catkin_create_pkg save_sensor_values rospy std_msgs sensor_msgs geometry_msgs

Now you need to build the packages in the catkin workspace:

    cd ~/catkin_ws
    catkin_make

### 3.2 The Code
Background:
* [Understanding ROS Nodes](https://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)
* [Writing a Simple Publisher and Subscriber (Python)](https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)
* [Examining the Simple Publisher and Subscriber](https://wiki.ros.org/ROS/Tutorials/ExaminingPublisherSubscriber)

First, create a `scripts` directory to store the Python scripts:

    roscd save_sensor_values
    mkdir scripts
    cd scripts

Here is the code, `save_imu_values.py` that I used to save the `header/stamp`, `angular_velocity`, and `linear_acceleration` in the `imu` topic. The IMU values are temporarily saved while the Node, `imu_listener` is alive. When the Node is shut down, the dictionary is converted into a `pandas.DataFrame` and saved as a CSV file, _imu.csv_.

```python
    #!/usr/bin/env python3

    import rospy
    from std_msgs.msg import String
    from std_msgs.msg import Header
    from sensor_msgs.msg import Imu
    from geometry_msgs.msg import Vector3
    from geometry_msgs.msg import Quaternion

    import numpy as np
    import pandas as pd


    imu_data = {
        'stamp/secs':[],
        'stamp/nsecs':[],
        'angular_velocity/x': [],
        'angular_velocity/y': [],
        'angular_velocity/z': [],
        'linear_acceleration/x': [],
        'linear_acceleration/y': [],
        'linear_acceleration/z': [],
    }


    def imu_callback(data):
        rospy.loginfo(f'\n \
            angular_velocity:\n \
                x: {data.angular_velocity.x}\n \
                y: {data.angular_velocity.y}\n \
                z: {data.angular_velocity.z}\n \
            linear_acceleration: \n \
                x: {data.linear_acceleration.x}\n \
                y: {data.linear_acceleration.y}\n \
                z: {data.linear_acceleration.z}')
        
        imu_data['stamp/secs'].append(data.header.stamp.secs)
        imu_data['stamp/nsecs'].append(data.header.stamp.nsecs)
        imu_data['angular_velocity/x'].append(data.angular_velocity.x)
        imu_data['angular_velocity/y'].append(data.angular_velocity.y)
        imu_data['angular_velocity/z'].append(data.angular_velocity.z)
        imu_data['linear_acceleration/x'].append(data.linear_acceleration.x)
        imu_data['linear_acceleration/y'].append(data.linear_acceleration.y)
        imu_data['linear_acceleration/z'].append(data.linear_acceleration.z)


    def imu_listener():
        rospy.init_node('imu_listener', anonymous=True)
        rospy.Subscriber('imu', Imu, imu_callback)
        rospy.spin()

    if __name__ == '__main__':
        imu_listener()
        df = pd.DataFrame(imu_data)
        df.to_csv('~/imu.csv ', index=False)
```

In the 'scripts' directory, create `save_imu_values.py` using the above code and make it executable.

     chmod +x save_imu_values.py

Add the following to your CMakeLists.txt. This makes sure the python script gets installed properly, and uses the right python interpreter.

    catkin_install_python(PROGRAMS scripts/save_imu_values.py
      DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
    )

Now you need to build the Node in the catkin workspace:

    cd ~/catkin_ws
    catkin_make

### 3.3 The Code Explained

```python
    #!/usr/bin/env python3
```

Every Python ROS Node will have this declaration at the top. The first line makes sure your script is executed as a Python script.

```python
    import rospy
    from std_msgs.msg import String
    from std_msgs.msg import Header
    from sensor_msgs.msg import Imu
    from geometry_msgs.msg import Vector3
    from geometry_msgs.msg import Quaternion
```

You must import `rospy` if you are writing a ROS Node. The `sensor_msgs.msg import` is so that we can use the `sensor_msgs/Imu` message type. Other imports will be needed for other sensor values; they are not necessary in this code. 

```python
    import numpy as np
    import pandas as pd
```

The `pandas import` is to use `pandas.DataFrame` and save the sensor values as a CSV file. The `numpy import` is not necessary in this code.

```python
    imu_data = {
        'stamp/secs':[],
        'stamp/nsecs':[],
        'angular_velocity/x': [],
        'angular_velocity/y': [],
        'angular_velocity/z': [],
        'linear_acceleration/x': [],
        'linear_acceleration/y': [],
        'linear_acceleration/z': [],
    }
```


It is the dictionary containing the lists that will temporarily save the sensor values.

```python
    def imu_callback(data):
        rospy.loginfo(f'\n \
            angular_velocity:\n \
                x: {data.angular_velocity.x}\n \
                y: {data.angular_velocity.y}\n \
                z: {data.angular_velocity.z}\n \
            linear_acceleration: \n \
                x: {data.linear_acceleration.x}\n \
                y: {data.linear_acceleration.y}\n \
                z: {data.linear_acceleration.z}')
        
        imu_data['stamp/secs'].append(data.header.stamp.secs)
        imu_data['stamp/nsecs'].append(data.header.stamp.nsecs)
        imu_data['angular_velocity/x'].append(data.angular_velocity.x)
        imu_data['angular_velocity/y'].append(data.angular_velocity.y)
        imu_data['angular_velocity/z'].append(data.angular_velocity.z)
        imu_data['linear_acceleration/x'].append(data.linear_acceleration.x)
        imu_data['linear_acceleration/y'].append(data.linear_acceleration.y)
        imu_data['linear_acceleration/z'].append(data.linear_acceleration.z)
```

`imu_callback(data)` saves the sensor values in the list mentioned above. It also calls `rospy.loginfo(str)`, which performs triple-duty: the messages get printed to the screen, it gets written to the Node's log file, and it gets written to `rosout.rosout`. `rospy.loginfo(str)` is not necessary in saving the values; it is simply used to show the user that the script is working properly.

```python
    def imu_listener():
        rospy.init_node('imu_listener', anonymous=True)
        rospy.Subscriber('imu', Imu, imu_callback)
        rospy.spin()
```

The Node `imu_listener` is created and `imu_callback` is invoked. The `spin()` code simply sleeps until the `is_shutdown() flag` is `True`.

```python
    if __name__ == '__main__':
        imu_listener()
        df = pd.DataFrame(imu_data)
        df.to_csv('~/imu.csv ', index=False)
```

When the Node is shut down, The dictionary that contains sensor values are converted into a `pandas.DataFrame` and saved as a CSV file, _imu.csv_ using the `to_csv()` method.

### 3.4 Result

First, run the Gazebo simulation and run the above script using the following command:

    rosrun save_sensor_values save_imu_values.py

When you shut down the Node using **Ctrl-C** the sensor values will be saved in _imu.csv_ in your home directory.

![Screenshot from 2023-07-02 22-39-12](https://github.com/iicebearr/MiliTech/assets/89824265/fe89b5f1-8fff-4e42-b77e-59db711e410c)


