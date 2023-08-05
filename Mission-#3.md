# Tasks
* 

'''python
#!/usr/bin/env python3

import rospy
from std_msgs.msg import String
from std_msgs.msg import Header
from nav_msgs.msg import Odometry
from geometry_msgs.msg import Twist
from geometry_msgs.msg import Vector3
from geometry_msgs.msg import Quaternion

import numpy as np
import pandas as pd
import math

def euler_from_quaternion(x, y, z, w):
        t0 = +2.0 * (w * x + y * z)
        t1 = +1.0 - 2.0 * (x * x + y * y)
        roll_x = math.atan2(t0, t1)
     
        t2 = +2.0 * (w * y - z * x)
        t2 = +1.0 if t2 > +1.0 else t2
        t2 = -1.0 if t2 < -1.0 else t2
        pitch_y = math.asin(t2)
     
        t3 = +2.0 * (w * z + x * y)
        t4 = +1.0 - 2.0 * (y * y + z * z)
        yaw_z = math.atan2(t3, t4)
     
        return roll_x, pitch_y, yaw_z # in radians


def set_target_vel(target_pos):
    kp_lin = 0.1
    kp_ang = 0.5

    x_diff = target_pos[0] - curr_pos[0]
    y_diff = target_pos[1] - curr_pos[1]

    target_yaw = math.atan2(y_diff, x_diff)
    control_linear_vel = 0.1 # kp_lin * math.dist(curr_pos, target_pos)
    control_angular_vel = kp_ang * (target_yaw - curr_yaw)

    return control_linear_vel, control_angular_vel


def get_curr (data):
    global curr_yaw, curr_pos

    x = data.pose.pose.orientation.x
    y = data.pose.pose.orientation.y
    z = data.pose.pose.orientation.z
    w = data.pose.pose.orientation.w
    curr_yaw = euler_from_quaternion(x, y, z, w)[2]

    curr_pos = [data.pose.pose.position.x, data.pose.pose.position.y]

def navigate(targets):
    min_dist = 0.01

    sub = rospy.Subscriber ('odom', Odometry, get_curr)
    pub = rospy.Publisher('cmd_vel', Twist, queue_size=10)
    rospy.init_node('vel_publisher', anonymous=True)
    rate = rospy.Rate(10) # 10hz

    num_target = len(targets)
    i = 0
    target_pos = targets[i]

    while not rospy.is_shutdown():
        control_linear_vel, control_angular_vel = set_target_vel(target_pos)
        
        twist = Twist()
        twist.linear.x = control_linear_vel
        twist.linear.y = 0.0
        twist.linear.z = 0.0
        twist.angular.x = 0.0
        twist.angular.y = 0.0
        twist.angular.z = control_angular_vel

        pub.publish(twist)

        rospy.loginfo(f'\n \
            Going towards [{target_pos[0]},{target_pos[1]}] (point {i+1}/{num_target}) with speed:\n \
            \n \
            linear:\n \
                x: {twist.linear.x}\n \
                y: {twist.linear.y}\n \
                z: {twist.linear.z}\n \
            angular:\n \
                x: {twist.angular.x}\n \
                y: {twist.angular.y}\n \
                z: {twist.angular.z}\n')
            
        target_dist = math.dist(curr_pos, target_pos)

        if target_dist < min_dist:
            i += 1

            if i == num_target:
                twist.linear.x = 0.0
                twist.linear.y = 0.0
                twist.linear.z = 0.0
                twist.angular.x = 0.0
                twist.angular.y = 0.0
                twist.angular.z = 0.0

                pub.publish(twist)

                break

            else:
                target_pos = targets[i]
        
        rate.sleep()    


if __name__ == '__main__':
    targets = [[1,1], [2,3]]
    navigate(targets)
         
'''