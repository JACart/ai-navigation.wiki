# **This page will walkthrough the steps needed to setup the cart for driving in a foreign environment. Before that can be done there are some prerequisite dependencies needed for the IMU.**

# **1. Dependencies**


# **2. Collecting Data**
Verify both the LIDAR and the IMU board (little PCB) is plugged in.  

The first step of setting up is collecting LiDAR and IMU data to build a map of the environment. Autoware is used to take this data form a Bag file and output a *.pcd file(pointcloud), which will act as your new map. To collect data, there is a mapping launch file which is located at 'ai-navigation/cart_control/launch/mapping.launch' Run the mapping launch file:

`roslaunch cart_control mapping.launch bagname:=NAMEARG`
**- The only argument to this launch file is bagname and is the name of the bag file**
- This bag file will be found in the .ros folder

Once this is running ensure that LiDAR and IMU data are being output by doing:

`rostopic echo /velodyne_points`

`rostopic echo /imu_data/data_raw`


Once the bag starts recording you may drive, **careful to make sure you have plenty of free space (~20GB was used for mapping East Campus plus some of main campus)**.

Once you're done recording it is safe to Ctrl+C the rosbag recording, the bag file will be saved to the directory ~/.ros.

Depending on the size of the bag file, you may need to split it into multiple files.  You can run a rosbag filter and specify the timestamps to split it.  ROS seems to like 3-ish minute bag files. With anything longer than that, the end point cloud data gets cut off.

# **3. Building the Map from Bag Data**
1. Start up Autoware
    - Change directories so that you are in the ~/autoware.ai/install/runtime_manager/share/runtime_manager/scripts folder
    - Open a new tab and run roscore
    - Execute ./run from the Autoware directory
2. Go to the simulator tab of autoware
3. Hit ref, locate your bag file, and click open
4. Press play and immediately press pause
5. Go to the computing tab of autoware
6. Click 'app' next to ndt_mapping
7. Check the inverted IMU box, click the dropdown and select /imu/data_raw
8. Click close
9. Click the checkbox next to ndt_mapping
10. Go back to the simulation tab
11. Play the rest of the bag file (you can increase the rate higher, 10 works well)
    - To watch in rviz
        1. Click the rviz button in the bottom right corner
        2. Open a config file
            - The one you want is located autoware/ros/src/.config and is ndt_mapping.config
12. Once the bag file is finished playing go back to the computing tab
13. When no new output is being generated in the terminal
14. Click app next to either ndt_mapping
15. Click pcd output and close
16. Uncheck the box next to either ndt_mapping or approximate_ndt_mapping
17. A singular pcd file will be generated
You can now shutdown autoware

When recording a large map, or expanding on the current map, the software CloudCompare can be used to merge point cloud files together.  It is a free piece of software (as of Spring 2022) and can handle aligning point clouds, merging, and exporting them.  
To align the point clouds: 
1. Import them all in, and use the built in align feature.  
2. You can then merge them all together into one cloud using the built in merge feature.
3. Navigate up to Tools->Other and select "Remove Duplicate Points".  Enter in 0.3 (this is consistent with the original full-campus map) and let it do its thing.
4. Next, click Save.  Select its output as ASCII (yes it is a .txt) and select "number of points" under the header. Click Export.  
5. Once the file is exported, you will need to modify the header.  Open up both the exported .txt file and an old .pcd file within a text editor.  Copy the entire header section from the old .pcd to the new one, changing both the "WIDTH" and "POINTS" values to the number of points (the number at the very top of the new file).  Rename the file to a .pcd file, and put it on the laptops in ~/AVData/.
6. Open the ./run.sh script and modify the launch parameters to specify the new map. 

Depending on the size of the map, it may take 60-120 seconds for the map to load into RViz.  

# **4. Calibrating the GPS Utility for the New Map**
In order for someone to summon the cart we need to translate the GPS location sent to the robotics code and convert it into our local coordinate frame. To do so the gps_util must be supplied a few parameters, these parameters are found in cart_planning/launch/constants.launch

Here is how you should modify the GPS Utility parameters:
*  **anchor_local:** An [X, Y] tuple representing the origin of the map, this can be found in RViz using the publish tool.  A good rule of thumb is that the origin is where the cart model was when map recording started there. Typically for single map recordings this is [0, 0].
*  **anchor_gps:** A [Latitude, Longitude] tuple representing where the **anchor_local** was but in GPS. To find this you should use Google Maps find where the origin of the pointcloud map is but in Google Maps. Right-Click and select "What's here?", a Latitude, Longitude coordinate should show somewhere (typically bottom screen). Enter this coordinate into the **anchor_gps** tuple parameter.

*  **test_loc_local:** An [X, Y] tuple representing a test point, to calibrate we need to give the GPS Utility a test point. Find an object like the corner of a building, or a light post or something in RViz that is also easily identifiable in Google Maps. Use the Publish Point tool in RViz to figure out the X and Y to enter into the **test_loc_local** tuple parameter.
* **test_loc_gps:** A [Latitude, Longitude] tuple representing the test point you identified earlier in RViz but on Google Maps latitude and longitude coordinates. 

**Some things to be aware of:**

Some inaccuracies should be expected to an extent, and inaccuracies would only increase the further the GPS request coming in is from the origin of the map.

The more accurate you are in selecting your tuples, the better the translation.

If you find some gross degree of inaccuracy adjusting the anchor_gps slightly to compensate may help.

# **5. Building a Path**
The map isn't enough to allow the cart to navigate, we need to translate the road network to a graph data structure. The global_planner node handles the graph data structure to determine a route to the destination. Fortunately a tool has been created to simplify the process, the path_creation node in the cart_planning package. This can be run by running the main ./run.sh script with the updated map, and by running the following command within the ai-navigation/cart_simulator/scripts directory:

`python path_creation.py [OPTIONAL: current graph file, located within ai-navigation/cart_planning/data/main.gml]

The tool will popup with instructions for use in the terminal window. However a more in-depth explanation of the different modes/args are as follows:

**Note: key presses are not registered unless the terminal is in focus, kinda like ROS turtlesim**

1. **auto_connect, on by default**, toggled by pressing the `w` key, will auto-connect nodes, in other words if there exists a predecessor node, when a new node is placed down they will be connected.

2. **auto_build, off by default**, toggled by pressing `b` key, will automatically place nodes a certain number of meters the cart goes (Default is 2, and is controlled by the AUTO_POINT_GAP variable in the node script). This works by essentially replaying the original bag file used to gather data. You can also drive the routes with the cart. **TODO: Give more info on replaying for this specific scenario**

The next few are point modes, essentially when you publish a point in RViz what do you want the path_creation node to do. **These are for manually building or manipulating the map. It is possible to not have to use these. WARNING: It is recommended that you turn off auto-connect before manually doing anything to a graph.**

Changing point mode, will override the currently selected point mode.

3. **Add, on by default**, toggled by pressing `a` key will place a node  where you published an RViz  point in RViz.

4. **Remove, off by default**, toggled by pressing `r` will select the node nearest to the published point in RViz and remove said node.

5. **Connect, off by default**, toggled by pressing `c` will connect two nodes. To do so switch into connect then in RViz publish a point for a first node then a second node.

6. **Line, off by default**, toggled by pressing `L` will create a line of nodes. To do so switch into line mode then in RViz publish a point for a first node the starting node, then a second node the ending node. The tool will create a line of points with points every amount of distance specified by the AUTO_POINT_GAP variable.

7. **Multi-Line, off by default**, toggled by pressing `m` will create a line of nodes like the line tool but the lines will chain together. This allows you to quickly create a road/lane. To do so switch into Multi-Line mode then in RViz publish a point for a first node the starting node, then a second node the ending node. The tool will create a line of points with points every amount of distance specified by the AUTO_POINT_GAP variable. However unlike the line mode you can now click a third point and a new line from the end of the first line to the third point will be created. You can do this as much as you'd like, however if you want to stop the connections of lines press `m` again to reset the state in the tool.

8. **Save graph**, To save the graph press G. This will be saved wherever directory the terminal running this node was in.

# **6. Allowing the System To Operate On the graph**
1. In ai-navigation/cart_planning/launch/constants.launch there is a parameter named graph_file, this should be changed to where the graph file is stored. 







