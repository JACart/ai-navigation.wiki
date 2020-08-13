# **Safety**
**The cart while having been tested through a variety of conditions, and safety being well accounted for. There are some general rules the robotics monitor in the back of the cart should follow.**
1.  **Eyes should always be scanning the surroundings as well as RViz to ensure that pathing is correct, and you should be looking ahead of the RViz path to ensure there are no potential issues.**
2.  **If a problem or obstacle is found to be a potential hindrance, the person next to the keys and manual/autonomous switch should be ready to switch to manual mode or shut down the cart.**
3.  **If the cart ever stops for any reason at all, whether its a temporary stop for an obstacle, or a permanent stop due to bad localization health, it should always be assumed the cart can continue operating at any time so long as the code is running.**
4.  **Everyone in the cart should be ready to communicate any obstacle to each other, it should not be assumed a safety driver or operator is aware of everything at all times.**

# Pre-Launch
**This includes instructions for a total systems launch, not just the ROS components**

**1.** Turn on the power inverter.

**2.** Ensure all devices are connected(**plug-in order does not matter**) including:
   - Arduino (USB)
   - Stereo Camera (USB)
   - Frontal Camera (USB)
   - 2D Lidar (USB)
   - DAC for Microphone and Speaker (USB)
   - Bose Soundlink (Bluetooth)
   - 3D Lidar (Ethernet Cable) : Make sure power is plugged into the velodyne board, and the ethernet cable from the board to the laptop.
- Connect to the 3D Lidar using the [velodyne_setup.sh](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/velodyne_setup.sh) file located in the ai-navigation root directory.
   - Once that is a go, to confirm you are receiving points from the LiDAR enter `roslaunch velodyne_pointcloud VLP16_points.launch`, then in a separate terminal/tab do `rostopic echo /velodyne_points` you should see point data appear in the terminal.
   - If no point data is showing or if the velodyne is getting timed out, go to your network settings and delete the wired profile, re-enable WI-FI then re-run the velodyne_setup script. If it continues to not work try a restart of the computer and running the script again.
- Reconnect to the Wi-Fi
    - This Wi-Fi network needs to be the same one as the networking team 
- Connect the cart battery to the 5V regulator 
- Connect the power cable, HDMI cable, and data cable for the touch to the interface display
    - Turn the display on
- Turn Raspberry Pi on
    - If it doesnt turn on double check that it is connected to power
- Plug keyboard and mouse into Raspberry Pi
- Connect Raspberry Pi to Wi-Fi network
- Start the user interface, follow the instructions below:
    - Open the terminal on the Raspberry Pi
    -  cd Desktop/cartui/cartui
    - npx serve build 
    - A localhost link will be provided, open that up
    - Hit F11 to make it full screen
   

**3.** Configuring devices **Note: not all devices need certain configuration TODO: Figure out an all encompassing bash script/param server combo to make this less cumbersome.**

   - run [findArduinoUSB.sh](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/findArduionUSB.sh) inside of the root ai-navigation directory. This will show you the connected devices.
   - Stereo Camera (USB) : The stereo camera name will be "Leopard_ZED", there will be two as each one represents one camera of the stereo camera. Its device file name should be placed into [Line 25 of cart_endpoints/launch/hardware_interface.launch]
      - Note: this might work automatically. If you have launched the cart and see " Invalid 'video_stream_provider': " then you have picked the wrong one.
   **We need to try device names**
   - 2D Lidar (USB) : The 2D LiDAR is ran and doesn't require much configuration, however it may need permission for reading and writing. You should be able to pull it's device filename from the findArduinoUSB.sh file, once you've found it(**TODO Get its name**) do `sudo chmod 666 /dev/ttyUSB**NUMBERHERE**`
 

# General Launching
If you simply want to run the cart in the real world, with no care for parameters. There is a bash file that exists for such purpose. This bash file can be found in the root directory of ai-navigation it is called "run.sh". Link to location: [Here](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/run.sh) You can disregard step 1 of the "Fine-tuned Parameter Launching" below and continue with step 2.


# Fine-tuned Parameter Launching

**1.** Run the system code using **(Note the arguments below)**: `roslaunch cart_control navigation.launch

There are three arguments that can be used for simple launching:
   - **realtime [default = true]**-Runs the system in a state of readiness for real-world function. Note if being used for real-world testing the argument endpoints must be turned on as well.
   - **simulator [default = false]**-Runs the system in a state of readiness for simulator testing. Launches Gazebo.
   - **replay [default = false]**-Runs the system in a state for bag replaying.

Additional arguments for fine tuned running:
- **endpoints [default = true]** (if true, the carts endpoints will launch(motor endpoint, pose tracking, etc))
   - **networking [default = true]** (if true the ros_client will launch)
   - **health [default = false]** (if true the health monitor will launch)
   - **voice [default = true]** (if true the speech_recognition will launch)
   - **pose [default = true]** (if true the pose tracking will launch)
   - **obstacle_detection [default = false]** (if true the obstacle_detection will launch)
   - **visualize_pose [default = false]** (if true the stereo camera image stream will be displayed in a window while running)

**2.** Once RViz and the Code are running, you should proceed to give a pose estimate through RViz of the orientation and positioning of the cart. **You should be very careful about this if the localization is not proper you may get dangerous and unexpected behavior. In theory the cart_health_monitor node should be actively monitoring the localization to ensure good health. However do not rely on this to always be reliable. **

**3.** A location needs to be given to the cart to go to, one possible way is to publish a point in RViz. A destination can also be given by publishing a Point message (`rostopic pub`) to the /destination_request topic. There is also the network functionality in which the Networking team's app can send a destination to the cart system. This is published under the /gps_request topic with a LatLong message.

**4.** Once a destination has been requested the global_planner node will determine a route to take to get to the destination, the cart should start driving. Closely monitor RViz to ensure the cart is following the determined route correctly and the localization is correct.

# Prepared/Example Launches
**It is recommended the launch files are analyzed to help with understanding the launch parameters.**

**General running of the entire system in the real world:**
- Use run.sh in the root directory of 'ai-navigation'
**OR**
- `roslaunch cart_control navigation.launch health:=1`
   - **`health:=1` is there to run the cart health monitor, if the cart health monitor ends up being pesky, just do without the argument.**


- **If you wanted to run in the Gazebo simulator, you would do:**
`roslaunch cart_control navigation.launch simulator:=0`

- **If you wanted to replay and watch a bag file:**
`roslaunch cart_control navigation.launch replay:=1`

- **If you wanted to run the cart but don't want the pose tracking running:**
`roslaunch cart_control navigation.launch pose:=0`