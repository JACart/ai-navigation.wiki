# Pre-Launch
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
- roslaunch cart_control navigation.launch
   - testing [default = true] (if true cart_endpoints will launch)
   - lidar [default = true] (if true the lidar drivers will launch)
   - networking [default = true] (if true the ros_client will launch)
   - health [default = false] (if true the health monitor will launch)
   - voice [default = true] (if true the speech_recognition will launch)
   - pose [default = true] (if true the pose tracking will launch)
   - obstacle_detection [default = true] (if true the obstacle_detection will launch)
   - visualize_pose [default = false] (if true the stereo camera image stream will be displayed in a window while running)
   - use_sim_time [default = false] ()
- Provide a 2D pose estimate for the cart in RVIZ to provide a starting point for localization for the cart
- After receiving a request for a ride from the phone app the cart should find a path to the preset way point (assuming phone app request GPS stuff is still broken)

# Prepared/Example Launches
**General running of the entire system in the real world:**

`roslaunch cart_control navigation.launch`