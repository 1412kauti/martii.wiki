# Create a Custom ROS Workspace
```
cd
mkdir -p Desktop/catkin_ws/src
cd Desktop/catkin_ws
catkin_make
```
# Create a new Package `martii`
```
cd
cd Desktop/catkin_ws/src
catkin_create_pkg martii rospy roscpp std_msgs
cd ..
catkin_make
```
