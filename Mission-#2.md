# Tasks
* Check topics of TurtleBot3.
* Move Turtlebot3 in a Circular path.
* Save the values of each sensor as a CSV file.

## Topics of TurtleBot3
Reference: [ROBOTIS e-Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/basic_operation/#topic-monitor-2)

The topics of TurtleBot3 can be checked with `rqt` provided by ROS.

### Launch a Gazebo simulation
First, a Gazebo simulation should be launched.

There are three TurtleBot3 models: `burger`, `waffle`, and `waffle_pi`. 

There are three simulation environments: `turtlebot3_empty_world`, `turtlebot3_world`, and `turtlebot3_house`.

![249688062-0200dfcf-964a-42a4-bf6f-24715c9be750](https://github.com/iicebearr/MiliTech/assets/89824265/8bb87b2d-9a4e-41fb-b140-9b60afdf49fc)

For example a simulation of a TurtleBot3 Burger in a empty world can be launched by:

    export TURTLEBOT3_MODEL=burger
    roslaunch turtlebot3_gazebo turtlebot3_empty_world.launch

### Display Topic Monitor
Run the `rqt` with command below in another terminal:

    rqt 

The topic monitor window can be displayed by selecting `plugin`/`Topics`/`Topic Monitor`.

![Screenshot from 2023-06-29 15-59-16](https://github.com/iicebearr/MiliTech/assets/89824265/460e1146-802e-4ddf-aa1c-97dd32e9e725)

To monitor the value of a topic, click the checkbox on the left of each topic.

## Move the TurtleBot
Reference: [ROBOTIS e-Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/basic_operation/#teleoperation-2)

There are two different ways to move the TurtleBot.
1. Use the provided package `turtlebot3_teleop`.
2. Publish data onto the topic `cmd_vel`.

### Using `turtlebot3_teleop`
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

### Publishing Data onto `cmd_vel`
Data can be published onto the topic `cmd_vel` using the message publisher, `rqt_publisher`.
Run the `rqt` with command below in another terminal:

    rqt 

The message publisher can be displayed by selecting `plugin`/`Topics`/`Message Publisher`.


## Save Sensor Values into a CSV File
I created a node that saves it as a CSV file when the node is ended.

Here is the code that I used to save the `header/stamp`, `angular_velocity` and `linear_acceleration` in the `imu` topic.

    Todo

The sensor values are temporarily saved in a list while the node is alive. When the node is ended, the dictionary is converted into a _pandas dataframe_ and saved as a CSV file, _imu.csv_ using the `to_csv()` method.

![Screenshot from 2023-07-02 22-39-12](https://github.com/iicebearr/MiliTech/assets/89824265/fe89b5f1-8fff-4e42-b77e-59db711e410c)


