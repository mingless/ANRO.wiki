To run current version simply roslaunch with:
>roslaunch anrobot_description trajectorydisplay.launch

to launch without gui use `gui:=false`  
to switch from linear to nonlinear interpolation during launch use `use_lin:=false`  
or during runtime change the parameter `/use_lin` with `rosparam set /use_lin ${value}`  

Target joint states can be set either with the JointStatePublisher's GUI or from command line with:

>rostopic pub /joint_states sensor_msgs/JointState '{header: auto, name: ["joint1", "joint2", "joint3"], position: [`a1`, `a2`, `d3`], velocity: [0.0, 0.0, 0.0], effort: [0.0, 0.0, 0.0]}' -1
