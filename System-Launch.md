# Pre-Launch
**TODO Do section on adding and configuring devices for launch**

- Ensure all devices are connected including:
   - Arduino (USB)
   - Stereo Camera (USB)
   - Frontal Camera (USB)
   - 2D Lidar (USB)
   - DAC for Microphone and Speaker (USB)
   - 3D Lidar (Ethernet Cable)
- Connect to the 3D Lidar using the velodyne_setup.sh file
- Check that you are now connected to an Ethernet network (it doesn't provide you internet to be clear). If you dont connect after running that file restart the computer and try again, also make sure the 3D Lidar is on (has power)
- Reconnect to the Wi-Fi
# Launch
**1.** Run the system code using **(Note the arguments below)**: `roslaunch cart_control navigation.launch *SOMEARGS*`

There are three arguments that can be used for simple launching:
   - **realtime [default = false]**-Runs the system in a state of readiness for real-world function. Note if being used for real-world testing the argument endpoints must be turned on as well.
   - **simulator [default = false]**-Runs the system in a state of readiness for simulator testing. Launches Gazebo.
   - **replay [default = false]**-Runs the system in a state for bag replaying.

Additional arguments for fine tuned running:
- **endpoints [default = true]** (if true, the carts endpoints will launch(motor endpoint, pose tracking, etc))
   - **networking [default = true]** (if true the ros_client will launch)
   - **health [default = false]** (if true the health monitor will launch)
   - **voice [default = true]** (if true the speech_recognition will launch)
   - **pose [default = true]** (if true the pose tracking will launch)
   - **obstacle_detection [default = true]** (if true the obstacle_detection will launch)
   - **visualize_pose [default = false]** (if true the stereo camera image stream will be displayed in a window while running)

**2.** Once RViz and the Code are running, you should proceed to give a pose estimate through RViz of the orientation and positioning of the cart. **You should be very careful about this if the localization is not proper you may get dangerous and unexpected behavior. In theory the cart_health_monitor node should be actively monitoring the localization to ensure good health. However do not rely on this to always be reliable. **

**3.** A location needs to be given to the cart to go to, one possible way is to publish a point in RViz. A destination can also be given by publishing a Point message (`rostopic pub`) to the /destination_request topic. There is also the network functionality in which the Networking team's app can send a destination to the cart system(**The usability of this is unknown at the moment**).

**4.** Once a destination has been requested the global_planner node will determine a route to take to get to the destination, the cart should start driving. Closely monitor RViz to ensure the cart is following the determined route correctly and the localization is correct.

# Prepared/Example Launches
**It is recommended the launch files are analyzed to help with understanding the launch parameters.**

**General running of the entire system in the real world:**
- `roslaunch cart_control navigation.launch realtime:=1 endpoints:=1 health:=1`
   - **`health:=1` is there to run the cart health monitor, if the cart health monitor ends up being pesky, just do without the argument.**


- **If you wanted to run in the Gazebo simulator, you would do:**
`roslaunch cart_control navigation.launch simulator:=0`

- **If you wanted to replay and watch a bag file:**
`roslaunch cart_control navigation.launch replay:=1`

- **If you wanted to run the cart but don't want the pose tracking running:**
`roslaunch cart_control navigation.launch realtime:=1 endpoints:=1 pose:=0`