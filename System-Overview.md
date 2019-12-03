
# System Overview

## What does the system look like(Tentative)

 ![AIRoboticsDiagramDraft](uploads/3d3bbec7596a69b24a4a268d35b73820/AIRoboticsDiagramDraft.png)

The system is set up to have many different sub-packages, each containing many different nodes that communicate both with nodes inside its relative package and outside to other packages.

Currently the packages are:

 - **cart_endpoints** - A package that contains nodes that process data on the ends of the system. In other words they are nodes that take in raw data and process data for the rest of the system to make decisions. Or they output data coming from inside the system to the outside world, or some outside device.
	-  **Nodes in cart_endpoints**:
	 - **motor_endpoint**: This node takes steering angles, velocities, and any other motor information to inform outside hardware(micro controller) what to do.
	 - **cart_health_monitor**: This node monitors various data, such as speed, and health of localization. If the health of anything appears to be wrong, the health monitor will send a warning or completely stop the cart depending on the issue.
	 - **client**: Talks to an outside server which in turn communicates with applications in the world to monitor the cart, or change the cart destination.
	 - **speech_recognition_trigger**:  Processes incoming speech data, and notifies the cart of any command(s) needed to be taken.
 ****
 - **cart_planning**  - A package that contains nodes that run the core of the planning and navigation code.
	 - **bus_route_nax** - A planner that makes the cart go in a bus-like loop around the X-Labs parking lot. It can receive destination requests and plan a path to the destination.
	 - **mind** - The center/brain of the core navigation code. It processes the current state of the cart and makes decisions on whether or not to stop the cart. It also does many of the navigation calculations itself. **It is recommended this be changed in the future**
	 - **To be continued**

