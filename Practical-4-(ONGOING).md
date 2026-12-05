> [!IMPORTANT]
Please note that there is a new Docker image, which resolves errors that shuts down RViz2 upon receiving a Nav2 goal. Please make sure you pull it again. If you already have the previous image locally, you will need to delete it first before pulling the updated version.


> [!CAUTION]
> **Generative AI policy**: You should not copy and paste large chunks of code from any AI tool, as this constitutes false authorship and is an academic offence. You must be able to explain all code you submit. Failure to do so may result with a zero mark. 

# Treasure Hunt!
In this practical, you will develop an autonomous mobile robot system capable of exploring an environment, detecting designated objects (treasures) and navigating towards them. Your robot must identify these treasures, estimate their locations, move close to them and report their locations on a map.

The challenge is to develop a system that can complete this task reliably and efficiently, while avoiding collisions with obstacles in the environment.

You will work with a TurtleBot3 in simulation, integrating the perception, coordinate transformation, navigation and exploration techniques introduced throughout the module. You will have a maximum running time of **5 minutes** to demonstrate your solution.

> [!IMPORTANT]
> **The final evaluation will use an unseen configuration of the environment.**. This practical will be assessed on simulation only. An optional robot demo, worth 10% additional bonus marks, will be arranged upon request. The overall layout and map will remain unchanged, but the positions of the treasures and additional obstacles may vary. Your solution must therefore be able to detect and respond to objects at previously unseen locations, rather than relying on pre-programmed positions or a fixed sequence of movements.
> 
> **There is an individual report associated with this practical.** This practical involves collaborative development, which means you are expected to work together on the implementation, including developing, debugging, testing and improving your system. However, your report must be independently prepared and reflect your own work and understanding. You should independently document and explain the overall system, its design decisions and logic, as well as your individual contribution. Any flowcharts, diagrams, figures or other materials included in your report must be your own work and should not be shared with group members. Failure to follow this requirement may result in a penalty.
>
> You must also **conduct your systematic evaluation independently**. While testing and discussing the system together during development is encouraged, the benchmarking presented in your individual report must be your own. This includes independently designing your test scenarios, conducting experiments, collecting and recording data, capturing evidence, and analysing the results. Do not share your exact individual benchmark scenarios, evaluation data, results, screenshots or analysis with your partner for inclusion in their report.
>
> Further details about the report requirements are available on Moodle.
## Learning objectives

By completing this practical, you should be able to: 
- Combine perception and navigation to detect, localise and approach objects.
- Use ROS2 and Nav2 to plan and execute autonomous navigation goals.
- Develop an exploration strategy for searching an environment efficiently.
- Evaluate the performance and limitations of an integrated autonomous robotic system.

## Goals


Your robot must autonomously explore the environment and locate as many treasures as possible within the allocated time. Treasures are represented by *ARUCO markers with ID 10*.

ARUCO markers placed throughout the environment also provide information that can help your robot explore and navigate more efficiently. However, note that these markers may be sparsely placed within the environment, hence it is a good idea to also develop a good exploration algorithm and use markers as extra support. You should consider how to use the information obtained from these markers as part of your exploration strategy. Similar to P3, each marker ID corresponds to a different instruction for your robot, as follows:

| Marker ID | Command                |
|-----------|------------------------|
| 0         | Approach this Marker   |
| 1         | Turn Left              |
| 2         | Turn Right             |
| 3         | Turn Around (Dead End) |

> [!NOTE]
> It would be a good design choice to turn around as soon as you see ID 3 instead of moving close to it as you do for ID 1 and ID 2.

For each treasure, your system should:
- Detect the treasures using associated ARUCO markers (ID 10) using the robot's camera.
- Transform the detected position into an appropriate reference frame using TF2.
- Navigate towards the treasure and stop at a safe distance of 0.5m from it.
- Report its estimated location using a visual marker in RViz2. (See References at the end of page  to learn about Markers)
- Keep track of discovered treasures to avoid repeatedly approaching or reporting the same treasure.
  
Your robot should also:
- Navigate without colliding with walls or other obstacles.
- Explore the environment rather than relying on a fixed sequence of movements.

## Developing your solution
There is no single prescribed approach to solving the treasure hunt. You should design and implement a system that integrates perception, exploration and autonomous navigation.

A basic working solution is a starting point, not the expected standard for a strong submission. Higher-quality solutions should demonstrate robust integration of the different components, effective exploration and navigation strategies, and reliable performance under the unseen evaluation conditions.

You are encouraged to experiment with different approaches, justify your design decisions and evaluate the strengths and limitations of your implementation.

# Setting up your environment
 
This practical uses an updated version of the comp4034_worlds package introduced in the previous practical.

1. Download [the comp4034_worlds package](https://github.com/RobotTeaching/COMP4034/blob/main/comp4034_worlds.zip) and extract into `ros2_ws/src`
1. **Replace your existing comp4034_worlds package with the updated version.** Make sure you do not end up with two copies of the package in your workspace.
1. Build your workspace and source the setup file:
   `cd ~/ros2_ws`
   `colcon build`
   `source install/setup.bash`
1. Launch the P4 simulation:
`ros2 launch comp4034_worlds turtlebot3_P4_A.launch.py`.

You should now see the simulated environment shown below.

![p4_maze](https://github.com/RobotTeaching/COMP4034/blob/main/p4_world.png)

# Task 1: Detecting and localising treasures using ARUCO markers and TF2
The first step in the treasure hunt is to detect the treasures and estimate their positions in the environment.

The robot's camera detects ARUCO markers and provides their estimated poses relative to the camera coordinate frame. However, these coordinates are not directly suitable for navigation. To navigate towards a detected treasure, we need to express its position relative to an appropriate robot or world coordinate frame.

In this task, you will use `tf2` to transform detected marker poses between coordinate frames.

> [!IMPORTANT]
> **Please don't skip reading this bit even if you think you have done this part for Practical 3 to make sure your version works as we expect!**

## Understanding coordinate transformations

In the previous practical, you worked with the translation and rotation estimates (`rvec, tvec`) returned bny ARUCO detection. These describe the markers pose relative to the camera's frame of reference, which isn't particularly useful if we want to know the markers (x,y) coordinates relative to the base of the robot. 

TF2 provides the transformations between the different coordinate frames associated with the robot. In this practical, you will use it to transform a marker pose from `camera_rgb_optical_frame` into `base_link`. This is a necessary step to 'collect' the Treasures located at these specific coordinates. 

[`image_node.py`](https://github.com/RobotTeaching/COMP4034/blob/main/image_node.py) is now updated to implement this transformation. Examine the changes and understand how the transformation is obtained and applied before incorporating the functionality into your own implementation. You may be asked about these changes in your demo.

First, we have our required imports:
```python
from tf2_ros import TransformListener, Buffer, TransformException
from tf2_geometry_msgs import do_transform_pose, PoseStamped
from scipy.spatial.transform import Rotation
```

Then, in the node's `__init__()` method, we initialise a `tf2` buffer and a listener. We also specify the source (reference) and target coordinate frames. The reference frame is the camera frame in which the marker is initially detected. The target frame is the robot's base frame, relative to which we want to express the marker position: 


```python
...
class ImageSubscriber(Node):
    
    def __init__(self):
        super().__init__('image_subscriber')
        self.tf_buffer = Buffer()
        self.tf_listener = TransformListener(self.tf_buffer, self)
        self.reference_frame = 'camera_rgb_optical_frame' # We need to transform from the camera..
        self.target_frame = 'base_link'      # to the base of the robot!

        ...
```

> [!CAUTION]
> Be careful when selecting coordinate frames. `camera_rgb_optical_frame` and `camera_link` use different axis conventions. Make sure you understand which frame your camera measurements refer to.


## Looking up and applying the transformation

In the node's callback, we can request the transformation between the two frames:

Now, in the `timer_callback()`, we have added some extra logic. The following code fragment queries if the transform we want is available. In this implementation we are running this every time the timer calls back, but we could also just save `cam_to_base` once.

```python
        ...
        try:
            #Find the transform that ROS2 provides (base from cam)
            cam_to_base = self.tf_buffer.lookup_transform(self.target_frame,
                                                          self.reference_frame,
                                                          rclpy.time.Time())
        except TransformException as ex:
            self.get_logger().info(f'Failed to get transform between {target_frame} and {reference_frame}: {ex}')
            return
        ...
```

Once the transformation is available, we can apply it to the detected marker pose. The `do_transform_pose()` function expects a pose with an associated reference frame. Therefore, we first construct a PoseStamped message using the translation and rotation returned by the ARUCO detector. The provided implementation converts the rotation vector into a quaternion and applies the transformation:



```python
                ...                
                marker_in_robot_frame = do_transform_pose(mpose.pose, cam_to_base)
                marker_coords = marker_in_robot_frame.position
                
                x,y,z = marker_coords.x, marker_coords.y, marker_coords.z
```

The resulting coordinates describe the marker's position relative to the robot's base frame.

> [!IMPORTANT]
> There may be a few things you don't understand in the code, so feel free to ask us questions if you struggle to incorporate it into your implementation.

## Testing your implementation
Run the updated image-processing node with the simulated robot positioned in front of an ARUCO marker.

Verify that:
- The marker is detected correctly.
- The estimated coordinates are expressed relative to the robot's base frame.
- The coordinates change consistently as the robot moves relative to the marker.

You will use this information to estimate treasure locations and determine navigation goals in the subsequent tasks.

> [!NOTE]
> The code provided is intended as a starting point. You should understand how the transformation works and adapt the implementation as necessary for your own system.

# Task 2: Autonomous navigation using Nav2
Detecting a treasure is only part of the challenge. Your robot must also be able to navigate autonomously towards a target location while avoiding obstacles.

In previous practicals, you controlled the robot by publishing velocity commands to `/cmd_vel`. This required you to implement movement behaviours and obstacle avoidance yourself.In this practical, you will use the ROS2 navigation stack [Nav2](https://docs.nav2.org/rolling/) to plan and execute navigation goals. Nav2 provides functionality for localisation, path planning, obstacle avoidance and robot control. 

A map of the environment is provided, so you do not need to implement a mapping algorithm for this practical *(say "Thank you Adrian")*. Instead, you will use the supplied map to localise the robot and navigate within the environment.

## Using the provided map

The  updated `comp4034_worlds` package includes a `maps` directory containing two files: 
- `p4_A_map.pgm`: the occupancy grid map
- `p4_A_map.yaml`: the map metadata, including its resolution and origin

The map is used by Nav2 to plan paths through the environment.

> [!IMPORTANT]
> We noticed a small gap in the original maps that made Nav2 compute infeasible paths. Please download the new map files here ([pgm](https://github.com/RobotTeaching/COMP4034/blob/main/maps/p4_A_map.pgm) and [yaml](https://github.com/RobotTeaching/COMP4034/blob/main/maps/p4_A_map.yaml)) and replace them with the old files in your comp4034_worlds/maps directory.

## Sorting out the params 

> [!CAUTION]
> This section was newly added on NOV19 at 17:00. 

By default, the NAV2 parameters on the robots are too safe! This causes the robots to often get stuck or think they’ve crashed when they’re perfectly fine. To avoid this, we’ve provided some updated costmap parameters.

Download the [waffle.yaml](https://github.com/RobotTeaching/COMP4034/blob/main/waffle.yaml) file and place it in: `COMP3043/src/turtlebot3/turtlebot3_navigation2/param/humble`
**There will already be a file of the same name there, make sure it’s replaced!**
Then, as is usual, run colcon build && source install/setup.bash

## Exploring Nav2 manually using RViz2

Before controlling Nav2 programmatically, familiarise yourself with its navigation functionality using RViz2.

1. Launch the `p4_A` world simulation as described above.
2. Open a new terminal, source your workspace and launch Nav2 with the supplied map:
   `ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=src/comp4034_worlds/maps/p4_A_map.yaml`.
3. You should see the map open in `RViz2`
4. Untick the `TF` checkbox, as it can get in the way. Then press the `Add` button, and look for the `RobotModel` display type. Once you've added it, find it in the left window, open up the dropdown, and set the Description Topic to `/robot_description`, you should now see your robot in the RViz2 window.
5. In `RViz2`, initialise the robot's pose by pressing the **2D Pose Estimate** button. Click and drag on the map to indicate the robot's estimated position and orientation. This provides Nav2 with an initial estimate of the robot's location, i.e. localises it. Once you've done this, you should see some colour. **You may need to do this multiple times to get a good estimate**
6. Once the robot is localised, use the **Nav2 Goal** tool to select a target location on the map.
7. Observe how Nav2 plans a path and controls the robot to reach the selected goal.

Experiment with different goal locations and observe how the robot responds to obstacles and changes in its surroundings.

> [!NOTE]
> Initialising the robot's pose in RViz2 is permitted for this practical. However, the navigation goals used by your final implementation must be generated by your own code.

Before moving on, in your RViz2 window (which should still have your map) click the `Publish Point` tool, and move your cursor over 5 different locations. Make a note of the `(x, y, z)` points that you can see in the bottom left of the screen. You'll need these later, so keep them safe in a comment or similar.

## Sending navigation goals from Python

Your treasure-hunt implementation must be able to send navigation goals programmatically. This will allow your perception system to identify a treasure and request that Nav2 navigates towards it.

So far you have seen the use of ROS2 topics, but to use NAV2 we will use the `NavigateToPose` action provided by Nav2. The main difference between a topic and an action is that when an action is *called* by an action *client*, an action *server* will begin to run some action code (in our case navigating to a given point) while providing consistent feedback. This feedback will allow your implementation to know if the robot made it to the requested point, if there was no path, or if it ran out of time.

### Creating a navigation package

For this practical you will create your own ROS 2 Python package rather than using skeleton code from the GitHub repository. You may choose to structure your code into two packages (one for navigation, one for vision) and link them using a launch file. 

In a terminal, navigate to your workspace's source directory in vscode, after you've started Docker:

`cd ~/ros2_ws/src`

To create a new python package with a node `nav_node`:

`ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name nav_node nav_package` 

You might need to reload your VSC window for the folder to show up.

Examine the generated package structure. You will need to configure the package dependencies and entry points in `package.xml` and `setup.py`. We explained how to do this in P2, but you can also use this [ROS 2 tutorial on creating a Python package](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) to help you understand these files.

### Implementing a Nav2 action client

Nav2 exposes navigation functionality through ROS2 actions. An action client sends a goal to the navigation server and can receive feedback while the robot is moving, as well as a result when the goal is completed.

In your `nav_node.py`, implement an action client for the `NavigateToPose` action to follow some waypoints. 

```python
    from nav2_msgs.action import NavigateToPose
```

Then create an action client connected to the /navigate_to_pose action:

```python
    self._action_client = ActionClient(self, NavigateToPose, '/navigate_to_pose')

```

Your implementation should follow the general structure of the [ROS2 Python](https://docs.ros.org/en/humble/Tutorials/Intermediate/Creating-an-Action.html) action client tutorial, but use the Nav2 [NavigateToPose](https://docs.ros.org/en/humble/p/nav2_msgs/action/NavigateToPose.html) action type.

You will need to:

1. Wait until the `/navigate_to_pose` action server is available.
1. Create a `NavigateToPose.Goal()` message.
1. Populate the target pose using one of your selected waypoints: `x`,`y` of the goal (you can also set the `orientation` of the goal if you want the robot to face a particular way, but careful, this is a quarternion)
1. Send the goal to the action server.
1. Handle the response and determine whether the navigation goal succeeded.


> [!IMPORTANT]
> - **You only need to implement the action client!** The action server runs with the `ros2 launch turtlebot3_navigation2...` command.
> - The `header` of `NavigateToPose` is important! You must provide the `header.stamp` (current ROS2 time) and `header.frame_id` (Take a look at the top of your rviz2 `Global Options > Fixed Frame`, this should be your frame)
> Take a look at [this](https://docs.ros.org/en/humble/Tutorials/Intermediate/Creating-an-Action.html) and [this](https://docs.ros.org/en/humble/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html) in the documentation to understand actions. 

[Nav2 API documentation](https://api.nav2.org/actions/humble/index.html#navigation)

When you are done, you should be able to run `ros2 run nav_package nav_node`, and (as long as the RViz2 map is running), the robot should head to that point all by itself! It's likely you'll need to occasionally re-run the `ros2 launch turtlebot3_navigation2...` command. 

### Putting things together

With the `nav_node` working, you can now start your treasure hunt implementation. As a starting point, use the transformed coordinates from the detected aruco markers as coordinate goals for the `nav_node`, enabling your robot to move to arucos it can see automatically.

> [!NOTE]
> This practical is open ended, meaning you can combine what you have learnt in this module in any way to solve the problem. However, this can also make it challenging to get started. **If you need a hint, or some help understanding how to solve a problem, the TAs are happy to help!**


## Indicative marking scheme: 
Practical 4 has team and individual elements:

**Group (same mark for everyone in the group):** the treasure-hunt demo on an unseen layout, and the quality of your group's code.

**Individual:** your viva (how clearly you present, how well you can explain your code, and how you evaluated your part) and your written report. 

> [!NOTE]
> Please note that this is an indicative guide and you may be given more marks for extra functionality or good programming practices. You must be able to explain your own code: if you can't explain significant parts of it, or can't change a requested behaviour, you may fail the component. Hardcoding treasure locations is not allowed, but hardcoded waypoints for exploring are fine.

### Group: demo and functionality

| Mark range | Description |
| -----------| ------------|
|80-100| The full   pipeline is very well implemented and integrated. The robot finds most/all of the   treasures on the unseen layout with no collisions. Robust under less favourable conditions: handles Nav2 failures, partial views and edge cases and performs intelligently when several markers in view. Exploration is efficient and makes use of the information from the other ArUco markers. Strong evidence of systematic testing across different layouts; the solution goes beyond the brief. Students can explain most, if not all, parts of their   code. |
| 70-79 | All required functionality is well implemented and integrated. The robot finds most of the treasures, and performs reliably on the unseen layout, stops   at the right distance, reports accurate markers and doesn't duplicate. There is a good exploration strategy. Handles some edge cases with only minor issues. Students can explain most, if not all, parts of their code. |
| 60-69 | Every stage of the pipeline works: the robot detects, localises, approaches, stops at about 0.5 m and correctly reports treasures. Weaknesses are in robustness rather than function: e.g. marker positions somewhat off, inconsistent stop distance, an occasional failed goal it doesn't recover from, or a minor collision. |
| 50-59 | All stages are attempted, but at least one doesn't work properly, so the chain often breaks: e.g. markers in the wrong frame, goals repeatedly fail, treasures re-reported, or the robot gets stuck with no recovery attempt. Treasures are found only occasionally and performance is inconsistent. Students can explain most, if not all, parts of their code. |
| 40-49 | Some detection or navigation works, but significant parts are incomplete: e.g. follows waypoints and detects treasures but can't navigate correctly to them. Finds 0–2 treasures; low 40s if nothing is found, high 40s if one or two are. Students can explain most, if not all, parts of their code [this is a   mandatory element of a pass mark]. |
| 30-39 | Only limited functionality is shown. Detection, localisation or navigation is substantially incomplete and the robot does not complete any part of the treasure hunt reliably. Students struggle to explain significant parts of their implementation. |
| 0-29 | Very little of the required functionality is shown, the implementation is largely incorrect, there is not enough evidence of a working solution, or the solution relies on hardcoded treasure locations. |

In your code, we also look for clear structure, meaningful names, sensible use of ROS 2 packages and launch files, parameters instead of magic numbers, and useful comments. Code quality is marked separately from whether the robot works.

### Individual viva

| Mark range | Description |
| -----------| ------------|
|80-100| You present the system design and your own contribution exceptionally well and confidently. You can explain all of your own code and how it fits into the whole pipeline, and you can change a requested behaviour on the spot. You describe a systematic evaluation of your part with measured results, understand its limitations and suggest sensible improvements.|
| 70-79 | Your presentation is clear and well organised. You explain your own code and the overall system well, with only minor gaps. Your evaluation is comprehensive and you discuss the results well. |
| 60-69 | Your presentation is good, with some lapses in clarity. You can explain most of your own code and have a reasonable picture of the whole system. Your evaluation is partly systematic, but some testing is ad hoc or the results are not discussed clearly. |
| 50-59 | Your presentation is understandable but lacks clarity or organisation. You can explain your own part at a basic level but are unsure how it connects to the rest of the system. Your evaluation is mostly ad hoc. |
| 40-49 | Your presentation is weak, and you can only explain parts of your own code. There is little evidence of evaluation. |
| 30-39 | You struggle to explain significant parts of your own code, or your contribution is unclear. There is no meaningful evaluation. |
| 0-29 | You cannot explain your code or your contribution, or you did not take part in the viva. |

### Individual written report

Your report is marked separately against the report criteria (methodology, evaluation and reflections). It must be your own work: screenshots, figures and data must be collected and prepared individually, not shared with your teammates.

## Robot demo

Groups will compete for the best overall performance, assessed based on the following criteria:

1. Object detection performance: Number of treasures successfully found within 5 minutes.
1. Safety: Number and severity of collisions and near-collisions.
1. Movement smoothness: Quality and smoothness of the robot's movements, assessed subjectively.

The highest-performing group will receive 10 bonus marks, with bonus marks decreasing for lower-ranked groups. The bonus marks will be distributed proportionally according to the number of participating groups. To qualify for bonus marks, the robot must demonstrate at least an acceptable level of performance. Non-functional robots or robots demonstrating poor performance will receive zero bonus marks.

The final rankings and corresponding bonus marks will be communicated after the trials. 


## References
[Working with Markers](https://docs.ros.org/en/humble/Tutorials/Intermediate/RViz/Marker-Display-types/Marker-Display-types.html) **NOTE**: This guide uses C++, but general structure of sending a `Marker` message to a topic of your choosing, then selecting that topic in rviz2 to display. If you have difficulties with this, let us help you!

[Creating a Python package](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)

[Creating an Action](https://docs.ros.org/en/humble/Tutorials/Intermediate/Creating-an-Action.html)

[Writing an Action Server Client](https://docs.ros.org/en/humble/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html)

[Navigate to Pose](https://docs.ros.org/en/humble/p/nav2_msgs/action/NavigateToPose.html)