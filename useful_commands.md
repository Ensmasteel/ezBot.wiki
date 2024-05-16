### to use teleop twist without nav2 but with the omnidirectional controller 
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard cmd_vel:=/omnidirectional_controller/cmd_vel_unstamped
```

### to give a params file to slam_toolbox
```bash
ros2 launch slam_toolbox online_async_launch.py slam_params_file:=src/ezbot_robot/config/mapper_params_online_async.yaml
```

### to do a static transform between map and scan for example
```bash
ros2 run tf2_ros static_transform_publisher "0" "0" "0" "0" "0" "0" "map" "scan"
```

### actuate servo 
```bash
ros2 topic pub /actuator_controller/commands std_msgs/msg/Float64MultiArray "data:
- 90.0"
```

# remappings 
https://docs.ros.org/en/humble/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html#remapping

and if using namespaces : 
https://github.com/ros2/ros2/issues/1235


# nav2 
https://navigation.ros.org/setup_guides/index.html
