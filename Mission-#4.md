```python
#!/usr/bin/env python3

import rospy
from sensor_msgs.msg import JointState

import numpy as np
import pandas as pd


def apply_gaussian_noise(sensor_value, mean=0, std_dev=1):
    noise = np.random.normal(mean, std_dev)
    return sensor_value + noise


def encoder_callback(data):
    global encoder_data, init_time_stamp

    error_timing = 10

    rospy.loginfo(f'\n \
        wheel_right_joint: {data.position[0]}\n \
        wheel_left_joint:  {data.position[1]}')
    
    encoder_data['stamp/secs'].append(data.header.stamp.secs)
    encoder_data['stamp/nsecs'].append(data.header.stamp.nsecs)

    if (data.header.stamp.secs - encoder_data['stamp/secs'][0]) > error_timing:
        wheel_right_noise = apply_gaussian_noise(data.position[0])
        wheel_left_noise = apply_gaussian_noise(data.position[1])
    
    else:
        wheel_right_noise = data.position[0]
        wheel_left_noise = data.position[1]
    

    encoder_data['wheel_right_joint'].append(wheel_right_noise)
    encoder_data['wheel_left_joint'].append(wheel_left_noise)


def encoder_listener():
    rospy.init_node('encoder_listener', anonymous=True)
    rospy.Subscriber('joint_states', JointState, encoder_callback)
    rospy.spin()


encoder_data = {
    'stamp/secs':[],
    'stamp/nsecs':[],
    'wheel_right_joint': [],
    'wheel_left_joint': []
}

if __name__ == '__main__':
    encoder_listener()
    df = pd.DataFrame(encoder_data)
    df.to_csv('~/encoder_noise.csv ', index=False)    
```