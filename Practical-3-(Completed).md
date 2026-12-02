# Robot vision

# Goals

The goal of this practical is to enhance your P2 behaviours by using visual information in the world to navigate through a maze. Visual Fiducial markers (ARUCO) will provide information that your robot can use to better traverse the maze.

By the end of this practical, you should be able to:
1. Use OpenCV for basic image processing to detect ARUCO markers.
2. Use visual information to modify the behaviour of your robot.
3. Understand and use ROS2 `CompressedImage` and `CameraInfo` messages.

## Before you begin

For this practical, we'll be using a new `world`. Start by downloading and extracting [this package](https://github.com/RobotTeaching/COMP4034/blob/main/comp4034_worlds.zip) in `ros2_ws/src`:



Then, as usual `colcon build` and `source install/setup.bash`.

Right, let's take a look at this world: `ros2 launch comp4034_worlds turtlebot3_P3_house.launch.py`. You should see the following:

![Robot in Maze](https://github.com/RobotTeaching/COMP4034/blob/main/p3_maze)

> [!NOTE]
> For this Practical, we recommend copying your Practical 2 implementation, and renaming it before continuing. (Remember to change the entry points if you need to)

A Maze! 

❓ Try and run your implementation from last week. How well does the robot traverse through the maze? (You might need to rotate your robot to face the start)

> [!WARNING]
> On some machines, the robot may not start facing towards the maze. You'll need to rotate it manually to face 'in' to the maze.

# Preface

The answer to the above question is probably that your robot didn't traverse too well. Luckily for us, the maze is littered with [Aruco Makers](https://docs.opencv.org/4.13.0/d5/dae/tutorial_aruco_detection.html).
These markers look like QR codes, but they have a different purpose. While QR codes are made to store a good amount of data that can be scanned pretty easily, fiducial markers, such as our arucos are instead focused on 
**being easy to detect from a range of distances and angles**, meaning while they don't store much data (only a single number up to 1000), they are incredibly useful for localization. 
Since our arucos are a known size, and we have a calibrated camera (we know the intrinsic camera matrix), we can do something pretty impressive: **estimate the 3D position of the marker**. Since this isn't a computer vision module, we won't focus on the maths of how this is done but you can find more details [here](https://medium.com/@calle_4729/using-mathematica-to-detect-aruco-markers-197410223f62).

# Task 1: Handling ROS2 images and using OpenCV to detecting and understand aruco markers.

We can listen to image topics very similarly to any other topic. Start by downloading [this new node](https://github.com/RobotTeaching/COMP4034/blob/main/image_node.py) and placing it in your workspace.
**Make sure you add an entry point for it!**

Use `ros2 run` to run the code, and see what it does when you move your robot in front of the aruco markers. Now, use your P2 implementation, or teleoperate the robot (`ros2 run turtlebot3_teleop teleop_keyboard`) to move your robot around the maze. Watch the terminal output.
You should see that the arucos are detected in the image, and some information is placed in the terminal.

❓ Can you tell what the rotation and transformation values are relative to? 
<details>
  <summary>Spoiler warning</summary>
  
  It's the camera! This should make sense, since we've worked out these values from nothing but the image
</details>

❓ Move the robot in a straight line towards a marker and see which value changes the most. Is it the value you expect?

❓ Now rotate the robot slowly in front of a marker and see what values change. Do these changes follow what you expect?
<details>
  <summary>Spoiler warning</summary>
  
  Because these values are all relative to the camera, the axes are different to what we'd expect! You would have noticed that in our position vector, Z is 'forward' rather than 'up' like we've come to be used to. Understanding the different frames of reference, and the transformations between them is an importantof robotics. For this practical, **you only need to worry about the distance to the marker (`translation[2]`) and it's value `marker_id`**, so we'll hold off on transforming these vectors to the robot's 'canonical' frame of reference. 
</details>


> [IMPORTANT!]
> Before the next step, read the code and use the comments to understand it.
> Don't skip this! You WILL need this knowledge for the final practical!


# Task 2: Traversing the Maze

With this code, you can tell when the robot sees a marker, how far away it is, and what its ID is. We have placed the markers such that they should help your robot get through the maze, but you'll still need to follow walls, and avoid crashing. Each marker ID corresponds to a different instruction for your robot, as follows:

| Marker ID | Command                |
|-----------|------------------------|
| 0         | Approach this Marker   |
| 1         | Turn Left              |
| 2         | Turn Right             |
| 3         | Turn Around (Dead End) |
| 4         | EXIT (do nothing)      |

> [!NOTE]
> For markers 1,2 and 3, you'll need to decide **when** to follow their instruction. As a clue: approach them first, and at some distance, perform their command, then continue forward (or wall following).

With your copy of your P2 implementation, use the provided code, and your own logic to improve your robot's ability to traverse the maze.

Some clarifications:
- You may need to manually/automatically rotate the robot at the start of each run if it doesn't face the maze
- You will need to decide how your robot handles traversal when it can't/hasn't seen a marker. We expect to see some combination of your wall following, object avoidance and random walk in these scenarios.
- Don't hard code any positions or movements!

> [!NOTE]
> You may find it helps to plot the path your robot is taking, and where it is finding the markers (this second part is a little tricky, as you will need to use `tf` to [convert from the camera to robot frame of reference](https://docs.ros.org/en/foxy/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Listener-Py.html).

# On the real robot
 We will be making a mini-maze for you to try your code on the real robot. The main difference between the simulation and real life in this practical is the different topic names, and the lighting that may introduce some noise in your ARUCO detection. This may require:
 1. You should use `ros2 topic list` when the real robot is on to figure out the topic names for the real robot.
 2. You may need to investigate some CV2 image processing to improve the ARUCO detection (such as greyscaling).

## Indicative marking scheme: 

> [!NOTE]
> Please note that this is an indicative guide and you may be given more marks for extra functionality or good programming practices. Also note that students are expected to explain their code well and may fail the component if they are unable to explain significant parts of their code or change requested behaviours.


80-100: All marker-related functionality is very well implemented and integrated with the P2 behaviours. The robot traverses the maze reliably in simulation and on the physical robot. Marker detection and responses are robust, including under less favourable conditions and handling edge cases, such as if a marker's instruction doesn't make immediate sense. There is strong evidence of systematic testing and debugging with different marker IDs, approach distances and navigation scenarios, and the solution goes beyond the expected requirements. Students are able to explain most, if not all parts of their code [this is a mandatory element for a pass mark].

70-79: All required functionality is well implemented. The robot correctly detects markers, interprets their instructions and integrates these with the P2 behaviours. Maze traversal is reliable in simulation and on the physical robot, and handles some edge cases with only minor issues. Students are able to explain most, if not all parts of their code [this is a mandatory element for a pass mark].

60-69: The core functionality works: the robot detects markers, interprets their instructions and combines these with P2 behaviours to navigate the maze. However, some aspects lack robustness. For example, it may occasionally respond incorrectly to a marker, execute a turn at an inappropriate distance, or struggle in certain navigation scenarios. Students are able to explain most, if not all parts of their code [this is a mandatory element for a pass mark].

50-59: The main functionality has been attempted, but there are noticeable flaws in how marker detection, marker instructions and P2 behaviours are integrated. For example, some marker commands may not be implemented correctly, transitions between behaviours may fail, or the robot may rely on incomplete logic to navigate the maze. Performance is inconsistent. Students are able to explain most, if not all parts of their code [this is a mandatory element for a pass mark].

40-49: Some marker detection or navigation functionality is present, but significant parts of the task are incomplete or do not work correctly. The robot struggles to respond appropriately to marker instructions or to combine them with the P2 behaviours. The physical robot demonstration may be missing or very poor. Students are able to explain most, if not all parts of their code [this is a mandatory element for a pass mark].

30-39: Only limited functionality is demonstrated. Marker detection or the use of marker information for navigation is substantially incomplete. The robot is unable to traverse the maze successfully. Students struggle to explain significant parts of their implementation. 

0-29: Very little of the required functionality is demonstrated, the implemented functionality is largely incorrect, or there is insufficient evidence of a working solution.