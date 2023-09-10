# Tasks
* Save the encoder values of each wheel as a CSV file.
* Navigate Turtlebot3 through a set of points by odometry.

## 1. Save Sensor Values into a CSV File

### 1.1 Package

I used the package `save_sensor_values` that I created during [Mission #2](https://github.com/iicebearr/MiliTech/wiki/Mission-%232). To create the package please refer to [this portion](https://github.com/iicebearr/MiliTech/wiki/Mission-%232#3-save-sensor-values-into-a-csv-file) of the Mission #2 article.

### 1.2 The Code

Here is the code, `save_encoder_values.py` that I used to save the `header/stamp`, and `position` in the `joint_states` topic. The encoder values are temporarily saved while the Node, `encoder_listener` is alive. When the Node is shut down, the dictionary is converted into a `pandas.DataFrame` and saved as a CSV file, **encoder.csv** in your home directory.

```python
#!/usr/bin/env python3

import rospy
from sensor_msgs.msg import JointState

import pandas as pd


encoder_data = {
    'stamp/secs':[],
    'stamp/nsecs':[],
    'wheel_right_joint': [],
    'wheel_left_joint': []
}


def encoder_callback(data):
    rospy.loginfo(f'\n \
        wheel_right_joint: {data.position[0]}\n \
        wheel_left_joint:  {data.position[1]}')
    
    encoder_data['stamp/secs'].append(data.header.stamp.secs)
    encoder_data['stamp/nsecs'].append(data.header.stamp.nsecs)
    encoder_data['wheel_right_joint'].append(data.position[0])
    encoder_data['wheel_left_joint'].append(data.position[1])


def encoder_listener():
    rospy.init_node('encoder_listener', anonymous=True)
    rospy.Subscriber('joint_states', JointState, encoder_callback)
    rospy.spin()


if __name__ == '__main__':
    encoder_listener()
    df = pd.DataFrame(encoder_data)
    df.to_csv('~/encoder.csv ', index=False)    
```

In the 'scripts' directory, create `save_encoder_values.py` using the above code and make it executable.

     chmod +x save_encoder_values.py

Add the following to your CMakeLists.txt. This makes sure the python script gets installed properly, and uses the right python interpreter.

    catkin_install_python(PROGRAMS
    scripts/save_imu_values.py
    scripts/save_encoder_values.py
      DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
    )

Now you need to build the Node in the catkin workspace:

    cd ~/catkin_ws
    catkin_make

### 1.3 Result

First, run the Gazebo simulation and run the above script using the following command:

    rosrun save_sensor_values save_encoder_values.py

When you shut down the Node using **Ctrl-C** the sensor values will be saved in **encoder.csv** in your home directory.

![image](https://github.com/iicebearr/MiliTech/assets/89824265/241917dc-2a9e-4ccd-9022-b0d0cf361a6b)

## 2. Navigate Turtlebot3

### 2.1 Create and Build a New Package

To create a package `navigation`, run the following command:
  
    cd ~/catkin_ws/src
    catkin_create_pkg navigation rospy std_msgs sensor_msgs geometry_msgs nav_msgs

Now you need to build the packages in the catkin workspace:

    cd ~/catkin_ws
    catkin_make

To add the workspace to your ROS environment you need to source the generated setup file: `~/catkin_ws/devel/setup.bash` by

    source ~/catkin_ws/devel/setup.bash

This can be done automatically by these commands:

    echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
    source ~/.bashrc


### 2.2 The Code
Background:
* [Understanding ROS Nodes](https://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)
* [Writing a Simple Publisher and Subscriber (Python)](https://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)
* [Examining the Simple Publisher and Subscriber](https://wiki.ros.org/ROS/Tutorials/ExaminingPublisherSubscriber)

First, create a `scripts` directory to store the Python scripts:

    roscd navigation
    mkdir scripts
    cd scripts

Here is the code, `navigate_by_odom.py`

```python
#!/usr/bin/env python3

import math
import rospy
from nav_msgs.msg import Odometry
from geometry_msgs.msg import Twist


def euler_from_quaternion(x, y, z, w):
    t0 = +2.0*(w*x + y*z)
    t1 = +1.0 - 2.0*(x*x + y*y)
    roll_x = math.atan2(t0, t1)
    
    t2 = +2.0*(w*y - z*x)
    t2 = +1.0 if t2 > +1.0 else t2
    t2 = -1.0 if t2 < -1.0 else t2
    pitch_y = math.asin(t2)
    
    t3 = +2.0 * (w*z + x*y)
    t4 = +1.0 - 2.0 * (y*y + z*z)
    yaw_z = math.atan2(t3, t4)
    
    return roll_x, pitch_y, yaw_z # in radians


def transform_coor(coor, coor_init, theta_init):
    x = coor[0]
    y = coor[1]

    x_init = coor_init[0]
    y_init = coor_init[1]

    x_t = math.cos(theta_init)*x - math.sin(theta_init)*y + x_init
    y_t = math.sin(theta_init)*x + math.cos(theta_init)*y + y_init

    coor_transformed = (x_t, y_t)

    return coor_transformed


def transform_coors(coors):
    global curr_yaw, curr_pos

    coor_init = curr_pos
    theta_init = curr_yaw
    
    coors_transformed = []

    for j in range(len(coors)):
        coors_transformed.append(transform_coor(coors[j], coor_init, theta_init))

    return coors_transformed 


def constrain(input, low, high):
    if input < low:
      output = low
    elif input > high:
      output = high
    else:
      output = input

    return output


def set_target_vel(curr_target):
    global curr_yaw, curr_pos

    kp_ang = 0.3
    max_ang_diff = 0.1

    lin_vel_normal = 0.15
    lin_vel_close = 0.1
    close_dist = 0.3

    lin_vel_max = 0.22
    ang_vel_max = 2.84

    x_diff = curr_target[0] - curr_pos[0]
    y_diff = curr_target[1] - curr_pos[1]

    target_yaw = math.atan2(y_diff, x_diff)
    yaw_diff = target_yaw - curr_yaw

    target_dist = math.dist(curr_pos, curr_target)

    if abs(yaw_diff) > max_ang_diff:
        lin_vel = 0.0
    elif target_dist < close_dist:
        lin_vel = lin_vel_close
    else:
        lin_vel = constrain(lin_vel_normal, -lin_vel_max, lin_vel_max)

    ang_vel = constrain(kp_ang*(yaw_diff), -ang_vel_max, ang_vel_max)

    return lin_vel, ang_vel


def get_curr (data):
    global curr_yaw, curr_pos

    x = data.pose.pose.orientation.x
    y = data.pose.pose.orientation.y
    z = data.pose.pose.orientation.z
    w = data.pose.pose.orientation.w
    curr_yaw = euler_from_quaternion(x, y, z, w)[2]

    curr_pos = [data.pose.pose.position.x, data.pose.pose.position.y]


def navigate(targets):
    global curr_yaw, curr_pos

    min_dist = 0.05

    sub = rospy.Subscriber ('odom', Odometry, get_curr)
    pub = rospy.Publisher('cmd_vel', Twist, queue_size=10)
    rospy.init_node('vel_publisher', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    twist = Twist()

    targets_transformed = transform_coors(targets)

    num_targets = len(targets)

    for i in range(num_targets):
        curr_target = targets[i]
        curr_target_transformed = targets_transformed[i]

        while not rospy.is_shutdown():
            lin_vel, ang_vel = set_target_vel(curr_target_transformed)
            
            twist.linear.x = lin_vel
            twist.linear.y = 0.0
            twist.linear.z = 0.0
            twist.angular.x = 0.0
            twist.angular.y = 0.0
            twist.angular.z = ang_vel

            pub.publish(twist)

            rospy.loginfo(f'\n \
                Going towards ({curr_target[0]},{curr_target[1]}) [point {i + 1}/{num_targets}] with speed:\n \
                \n \
                linear:\n \
                    x: {twist.linear.x}\n \
                    y: {twist.linear.y}\n \
                    z: {twist.linear.z}\n \
                angular:\n \
                    x: {twist.angular.x}\n \
                    y: {twist.angular.y}\n \
                    z: {twist.angular.z}\n')
                
            target_dist = math.dist(curr_pos, curr_target_transformed)

            if target_dist < min_dist:
                break

            rate.sleep()    
    
    twist.linear.x = 0.0
    twist.linear.y = 0.0
    twist.linear.z = 0.0
    twist.angular.x = 0.0
    twist.angular.y = 0.0
    twist.angular.z = 0.0

    pub.publish(twist)
    
    rospy.loginfo("Navigation Complete!\n")


if __name__ == '__main__':
    targets = [(1,-1),(3,1),(4,0)]
    navigate(targets)         
```

In the 'scripts' directory, create `navigate_by_odom.py` using the above code and make it executable.

     chmod +x navigate_by_odom.py

Add the following to your CMakeLists.txt. This makes sure the python script gets installed properly, and uses the right python interpreter.

    catkin_install_python(PROGRAMS
    scripts/navigate_by_odom.py
      DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
    )

Now you need to build the Node in the catkin workspace:

    cd ~/catkin_ws
    catkin_make

### 2.3 Result
First, set the variable `targets` to the list of (x,y) coordinates (in the frame of the turtlebot) you wish Turtlebot3 would navigate through. For example, in the above script,     `targets = [(1,-1),(3,1),(4,0)]`. Turtlebot3 will navigate through points (1,-1), (3,1), (4,0) in order.

Then, run the Gazebo simulation and run the above script using the following command:

    rosrun save_sensor_values save_encoder_values.py

![Screenshot from 2023-08-08 09-38-59](https://github.com/iicebearr/MiliTech/assets/89824265/cba92dcf-7e09-4779-b5a6-656c9b37971a)
![Screenshot from 2023-08-08 09-39-20](https://github.com/iicebearr/MiliTech/assets/89824265/2d28962a-bdcf-4ded-9415-1dd7246cd237)
![Screenshot from 2023-08-08 09-39-38](https://github.com/iicebearr/MiliTech/assets/89824265/53fafbf4-cf4b-41c1-b3f7-ee842601bb6c)




