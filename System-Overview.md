
# System Overview

## What does the system look like(Tentative)

 ![AIRoboticsDiagramDraft](uploads/3d3bbec7596a69b24a4a268d35b73820/AIRoboticsDiagramDraft.png)

The system is set up to have many different sub-packages, each containing many different nodes that communicate both with nodes inside its relative package and outside to other packages.

The functional packages of the cart, cart_endpoints and cart_planning are as follows:

**cart_endpoints** - A package that contains nodes that process data on the ends of the system. In other words they are nodes that take in raw data and process data for the rest of the system to make decisions. Or they output data coming from inside the system to the outside world, or some outside device. The nodes in this package are as follows:

- **motor_endpoint**: This node takes steering angles, velocities, and any other motor information to inform outside hardware(micro controller) what to do.
- **cart_health_monitor**: This node monitors various data, such as speed, and health of localization. If the health of anything appears to be wrong, the health monitor will send a warning or completely stop the cart depending on the issue.
- **ros_client**: Talks to an outside server which in turn communicates with applications in the world to monitor the cart, or change the cart destination.
- **speech_recognition_trigger**: Developed by Machine Learning team in coordination with Robotics.  Processes incoming speech data, and notifies the cart of any command(s) needed to be taken.
- **obstacle _detector**: Processes front 180 degrees of LiDAR data and attempts to group segments/lines coming from the LiDAR into clusters. It then creates a buffer circle around the clusters and publishes them so navigation nodes can make crucial local navigation decisions.
- **gps_node**: Takes incoming GPS data from Velodyne 3D LiDAR GPS module, and publishes them, in particular to the client node, so that it may let any interested outside applications know the current location of the cart.
- **pose_tracking**: Developed by Machine Learning team in coordination with Robotics. Keeps track of the state of the passenger in the cart, makes crucial decisions such as whether or not the passenger is not safely secured in the cart, passenger enter/exit, etc.   
- [**local_planner**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/local_planner.py): A prototype planner that takes in heading data from the Pure Pursuit controller, and obstacles from the obstacle detector node. It uses this information to decide whether or not to stop for a potentially impeding obstacle. Because it is a local planner it is expected to be able to handle obstacle avoidance eventually.   
<br />

**cart_planning**  - A package that contains nodes that run the core of the planning and navigation code. The nodes in this package are as follows:

- [**bus_route_nav**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/bus_route_nav.py): A planner that makes the cart go in a bus-like loop around the X-Labs parking lot. It can receive destination requests and plan a path to the destination. No longer in use and is being replaced by the more flexible global_planner node.
- [**mind**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/mind.py): The center/brain of the core navigation code. It processes the current state of the cart and makes decisions on whether or not to stop the cart. It also does many of the navigation calculations itself. **It is recommended this be changed in the future**
- [**add_local_points**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/add_local_points.py): Adds a series of waypoints that determine where the cart can navigate, the bus_route_nav actually creates a shortest path based on those waypoints. **No longer in active use.**
- [**cubic_spline_planner**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/cubic_spline_planner.py): When given a series of points for the cart to navigate, these points can lead to very jagged turns, a cubic spline is essentially a curved line based on an original navigation line that helps smooth out the path, namely the turns.
- [**global_planner**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/global_planner.py): A planner that loads a pre-created NetworkX GML Graph file representing a route/routes. It processes incoming destination requests against the graph and uses Dijkstra to find the shortest path to the requested location.
- [**gps_util**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/gps_util.py): Node that converts GPS coordinates into local ROS XYZ coordinates the cart can understand in its coordinate frames.
- [**pure_pursuit**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/pure_pursuit.py): Pure Pursuit controller, it creates a look ahead point along a cubic spline, and that look ahead point is always ahead of the cart and following the spline while the cart continuously tries to navigate to that look ahead point. Also provides many important navigation metrics such as velocity and heading required to get to the look ahead point.
- [**transformations**](https://git.cs.jmu.edu/av-xlabs-19/robotics/ai-navigation/blob/master/cart_planning/scripts/transformations.py): Provides many useful transformation functions.
- **path_creation**: Tool that allows you to quickly build a route and save said route as a directed graph. Aside from being able to publish points in Rviz the tool can also simply record waypoints as you drive the cart and use that as a basic route.
****
### Non-Code Packages
There are many other packages involved in the cart code. However they are largely non-code based. These packages are as follows.

- **cart_control**: A package containing various launch files which allow us to quickly and easily run many different configurations of the cart code. For example it allows us to run the cart with no GPS or allows us to run it without any simulations, etc.

- **cart_simulator**: Provides many different resources for having the cart be simulated accurately. Contains robot model descriptions that attempt to as accurately as possible model the cart from real life in the simulation environment.

- **cart_util**: Contains several utilities such as scripts for automating setup of certain tedious tools or testing scripts for testing individual hardware or software components.

- **golf_cart**: Contains 3D golf cart models that give a more realistic view/representation of the cart in simulation.

- **navigation_msgs**: Contains many of our custom messages that our nodes use to communicate with each other. For example there is a message that can contain a list of obstacles and their positions. Because an existing message does not exist for the application or is bloated it was often best to create our own custom messages that ferried various data between nodes.

