To run current version:
>roslaunch anrobot_description trajectorydisplay.launch

Set target joint states with:

>rostopic pub /target_joint_states sensor_msgs/JointState '{header: auto, name: ["joint1", "joint2", "joint3"], position: [`a1`, `a2`, `d3`], velocity: [0.0, 0.0, 0.0], effort: [0.0, 0.0, 0.0]}' -1
