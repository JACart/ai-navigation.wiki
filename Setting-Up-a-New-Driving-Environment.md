# **This page will walkthrough the steps needed to setup the cart for driving in a foreign environment. Before that can be done there are some prerequisite dependencies needed for the IMU.**

# **1. Dependencies**
**TODO**

# **2. Collecting Data**
The first step of setting up is collecting LiDAR and IMU data to build a map of the environment. Autoware is used to take this data form a Bag file and output a *.pcd file(pointcloud), which will act as your new map. To collect data, there is a mapping launch file which is located at **TODO**. Run the mapping launch file:

`roslaunch **TODO** mapping.launch`

Once this is running ensure that LiDAR and IMU data are being output by doing:

`rostopic echo /velodyne_points`

`rostopic echo /imu_data_**TODO**`

If data is indeed being output, you can start recording and driving the cart.
In a separate terminal/tab start recording: `rosbag record -a`

Once the bag starts recording you may drive, **careful to make sure you have plenty of free space (~20GB was used for mapping East Campus plus some of main campus)**.

Once you're done recording it is safe to Ctrl+C the rosbag recording, the bag file will be saved to the directory the terminal is currently pointing to.

# **3. Building the Map from Bag Data**
**TODO**

# **4. Building a Path**
The map isn't enough to allow the cart to navigate, we need to translate the road network to a graph data structure. The global_planner node handles the graph data structure to determine a route to the destination. Fortunately a tool has been created to simplify the process, the path_creation node in the cart_planning package. This can be run doing:

`rosrun cart_planning path_creation`

The tool will popup with instructions for use in the terminal window. However a more in-depth explanation of the different modes/args are as follows:

**Note: key presses are not registered unless the terminal is in focus, kinda like ROS turtlesim**

1. **auto_connect, on by default**, toggled by pressing the `w` key, will auto-connect nodes, in other words if there exists a predecessor node, when a new node is placed down they will be connected.

2. **auto_build, off by default**, toggled by pressing `b` key, will automatically place nodes a certain number of meters the cart goes (Default is 2, and is controlled by the AUTO_POINT_GAP variable in the node script). This works by essentially replaying the original bag file used to gather data. **TODO: Give more info on replaying for this specific scenario**

The next few are point modes, essentially when you publish a point in RViz what do you want the path_creation node to do. **These are for manually building or manipulating the map. It is possible to not have to use these. WARNING: It is recommended that you turn off auto-connect before manually doing anything to a graph.**

Changing point mode, will override the currently selected point mode.

3. **Add, on by default**, toggled by pressing `a` key will place a node  where you published an RViz  point in RViz.

4. **Remove, off by default**, toggled by pressing `r` will select the node nearest to the published point in RViz and remove said node.

5. **Connect, off by default**, will connect two nodes. To do so switch into connect then in RViz publish a point for a first node then a second node.

6. **Save graph**, To save the graph press G.

**TODO Lane Modes**

**TODO tell Global_planner where the graph is at.**




