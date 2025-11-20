# Robot vision and navigation
The goal of this minitask is to develop a robot behaviour where the robot patrols between three pre-determined locations, searching for a green object at each location. If the robot finds the location, it should trigger its second behaviour and beacon towards the object until it gets close. 
 
**The deadline for this minitask is 23:59 Monday 24/11/2025. You will need to demo your code on a robot to a lab TA to get full marks.**

# Goals
By the end of this minitask, you should be able to:
1. Create a map for your robot
2. Use the action server to send movement goals and get updates on their completion 
3. Use launch files to manage multiple ROS2 nodes
4. Understand and use ROS2 image topics and messages
5. Use OpenCV to do basic colour slicing on an image

# Before you begin

This minitask requires us to set up our Gazebo environment to make things a bit easier for us. Open up the TurtleBot3 House environment in Gazebo using `ros2 launch turtlebot3_gazebo turtlebot3_house.launch.py`.

First, we need to make sure our robot can "see" the green trash can in the house as green. It's very dark in the house, so we'll need to add a light! 
1. Run `rqt` in a new terminal, add an image view (Plugins -> Visualisation -> Image View), and select the `/camera_depth/image_raw` topic from the drop-down. 
2. In Gazebo, position your robot so it is in front of the green trash can (see image below)
3. Add a spot-light from the Gazebo toolbar (circled in red in the image)

![Robot in front of trash can, no light](https://github.com/RobotTeaching/COMP4034/blob/main/images/rqt1.png)

You can position the light much like you can move your robot around, including changing its orientation. Play about with it until you're happy your robot can "see" that the trash can is green (you can always add another light, if you can't get it right with just one).

![Robot can see the green colour in the trash can](https://github.com/RobotTeaching/COMP4034/blob/main/images/rqt2.png)

Finally, you can move your robot to its start position - use the image below for an approximate location. Task 1 has you making a map, and for speed do not drive your robot past where the red line is shown in the image below (we won't be using that half of the map for this task). 

![MT3 starting position in Gazebo](https://github.com/RobotTeaching/COMP4034/blob/main/images/mt3%20start.png)

**You may have noticed my Gazebo textures look kind of strange!** This is a fairly common rendering bug in Gazebo, likely caused by a conflict with the graphics card driver in my machine. If this happens to you, you can use `rqt` to check if the robot's camera is able to see the textures correctly. In my case, it can! So we can ignore the textures in Gazebo being wrong since it's just a visual glitch and won't affect the running of the robot.


# Task 1: Using actions for navigation

## Part 1: making a map

### IMPORTANT UPDATES

We have now added maps to the repository [here](https://github.com/RobotTeaching/COMP4034/tree/main/maps), since making your own map might take a very long time. **you still need to read the next section to understand what it represents, how it's made, and how to use it!**

### continued

In order for your robot to move autonomously, you must be able to generate a map of the world. To do this, you'll use the SLAM functionality of the [ROS2 Nav2 Stack](https://docs.nav2.org). Our turtlebots have a SLAM tool known as `cartographer`, you'll start by creating a map using teleop. 

❗**Remember to source each of your terminals❗**

Run `colcon build`. Then, `ros2 launch turtlebot3_gazebo house.launch.py.` You should see a lovely flat for your robot to explore.

Then, in another terminal, run: `ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True`. You should see `rviz` open.

In the rviz window, feel free to untick the `TF` box, as it can get in the way, then press `Add`, and look for the `RobotModel` display type. Once you've added it, find it in the left window, open up the dropdown, and set the `Description Topic` to `/robot_description`, you should now see your robot in the rviz window. Additionally, you should also see the `LaserScan` from the Lidar sensor (Red points). And a background map, made of 3 different colored pixels.

❓What do the three different map colours represent?

❓Where do you think the origin of this map is?

Now, to make a full map, you will need to drive your robot around. Use the teleoperation node (`ros2 run turtlebot3_teleop teleop_keyboard`) in a new terminal, and move around the house until you have a full map. *You might want to increase the `Step Size` in Gazebo, or you'll be mapping for a while...*

Once you are happy with your map, create a folder `maps` in `src`, and then save the map by running `ros2 run nav2_map_server map_saver_cli -f src/maps/my_map`. **You might need to run this command 2-3 times before it works **

Kill all your terminals before proceeding.

## Part 1.5: Testing autonomous navigation

Relaunch the turtlebot house world, then, run the following command to start the turtlebot navigation node: `ros2 launch turtlebot3_navigation2 navigation2.launch.py map:=src/maps/my_map.yaml`. You should see your map in rviz! Then, press the `2D Pose Estimate` button, and click where on the map the robot is. This is *localization*, where we tell the robot where it is on our map. Once you've done this, you should see some colours. Follow the same steps from above to get rid of the TF mess, and have the robot appear.

Now, press `Nav2 Goal`, click where ever you want your robot to go, and then watch your gazebo simulation, the robot should find its own way. Feel free to play around with this.

❓Can you tell what these colours represent?

## Part 2: Telling the robot where to go in code.

❗**For this minitask, you will be creating your own packages rather than pulling skeleton code from this GitHub**. You will structure your code into two packages (one for navigation, one for vision) and link them using a launch file. 

You will need to create the navigation package by running `cd ros2_ws/src` (in vscode, after you've started Docker!) and then `ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name nav_node nav_package`. You might need to reload your VSC window for the folder to show up.

Take a look at the package structure that has been created. You will need to edit the `package.xml` and the `setup.py` files to include descriptions of the node, your names, and a few other details. You can use this page on [ROS2 packages](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) to help you understand these files.

Now in `nav_node.py`, you will call the nav2 action client to follow some waypoints. In your rviz window (which should still have your map) clock the `Publish Point` tool, and move your cursor over 5 different locations. Make a note of the `(x, y, z)` points that you can see in the bottom left of the screen. You'll need these later, so keep them safe in a comment or similar.

Now that we have a map, we want to control the robot using goal points, rather than using the naive `/cmd_vel` from the last minitask. Take a look at [this](https://docs.ros.org/en/humble/Tutorials/Intermediate/Creating-an-Action.html) and [this](https://docs.ros.org/en/humble/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html) in the documentation to understand actions. 

You will need to begin by implementing an action client (like the one found [here](https://docs.ros.org/en/humble/Tutorials/Intermediate/Creating-an-Action.html)), that calls the `navigate_to_pose` action, with the action type `from nav2_msgs.action import NavigateToPose`. 

**Note: you only need to implement the action client!**

❗ HINT #1: `self._action_client = ActionClient(self, NavigateToPose, '/navigate_to_pose')`

❗ HINT #2: [here](https://docs.ros.org/en/humble/p/nav2_msgs/action/NavigateToPose.html) is the definition of `NavigateToPose`, you'll have to set `NavigateToPose.goal()` to the right thing. For now, use one of your chosen waypoints as the x,y of the goal.

❗ The `header` of the above message is important! You must provide the `header.stamp` (current ros time) and `header.frame_id` (take a look at the top of your rviz `Global Options > Fixed Frame`)


When you are done, you should be able to run `ros2 run nav_package nav_node`, and (as long as the rviz map is running), the robot should head to that point all by itself! 

# Task 2: Vision with the OpenCV bridge

In the last minitask, your had your robot perform behaviours based on the Lidar sensor. To enable your robot to react to visual cues, you'll use some simple computer vision with the [OpenCV](https://docs.opencv.org/4.12.0/) library. You will create a node that subscribes to the camera feed, processes the data, then publishes details about green objects. Similar to before, create another package (Hint: `ros2 pkg create...`) called `eye_package` with a node called `eye_node`. Once you've done this, open `eye_node.py`, this is where you will create this node. 

## Part 1: I love green!

At the bottom of this wiki page, you'll find some code for `eye_node.py`. Paste it into your file, `colcon build`, source, then `ros2 run` it. You should see something like this:

![turtlebot_view](https://github.com/RobotTeaching/COMP4034/blob/main/images/camera.png)

You can use `rqt` to see the robot's camera, by adding a "plugin -> visualisation -> image" view. Select the robot's camera topic from the drop-down. You can also view the robot's camera view in `rviz` by using a similar process. 

❓ Use teleop to drive the turtlebot around, and see the world from it's perspective.

Currently, this node is using `cv2.imshow` to display the camera view. We would like to detect green objects. You need to edit your `eye_node` to find the [centroid](https://www.geeksforgeeks.org/python/python-opencv-find-center-of-contour/) of green objects by [colour filtering](https://www.geeksforgeeks.org/python/filter-color-with-opencv/):

❗ HINT #1: filter the image first before finding the centroid of the filtered area

Display your processed image. It should look something like this:

![turtlebot_view](https://github.com/RobotTeaching/COMP4034/blob/main/images/just_green.png)

❓ How can we make sure that what we've detected is a real green object, and not a small visual artifact?

❓ Colours are all perfect in simulation. How do you expect this to change on the real robot?

Now you have a point in the image which you know points to a green object. We want your robot to go towards the green objects *(robots love the colour green)* therefore we need a way to pinpoint *where* this object is, so we can then use our `nav_node` to take us there. Conveniently, our robots are equipped with calibrated depth cameras, which we can use to determine where a given pixel is in 3D space!

## Part 2: How far is that?
The robots are equipped with a depth camera, which shows both the RGB image available on `/camera_depth/image_raw` and depth information on `/camera_depth/depth/image_raw`. The cameras use stereoscopic vision to determine depth (if you look at the camera module, you'll see it has several lenses) as well as IR technology. 

❓ What's the operating range for the depth camera? You'll need to take a look at the [technical specification](https://www.intel.com/content/www/us/en/products/sku/190004/intel-realsense-depth-camera-d435i/specifications.html).

❓ Find out the message type of `/depth/image_raw` - which part relates to the depth information?

We need to convert the pixel in the image that corresponds to the centroid of the green object to an `(x, y, z)` coordinate in the robot's world. This is technically beyond the scope of the module, but you can read more into it if you like. The `eyes_node` code below includes methods to do this for you. You can verify that it works by using the `turtlebot3_world` file to put your robot in front of a green object and get the centroid, then use RViz to estimate if the object is where the code says it's going to be. **Read the code carefully, especially the comments! You will need to add your code from above in a certain place...**

## Part 3: Tell the world

So far you have only subscribed to messages, however, to use our processing above, we need to publish to a topic, so `nav_node` can listen in. Your `eye_node` should publish the `(x, y)` coordinates of all the green objects it has found. To do this, create a publisher inside `eye_node` using the [tutorial available](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html#write-the-publisher-node). 

❓ Why do you only need to worry about publishing the `(x, y)` of the object? What can you do about the `z` component?

Instead of "String", you will probably want to use the message type "Point" (you can find the structure of that message [here](https://docs.ros2.org/latest/api/geometry_msgs/msg/Point.html). 

When your `eye_node` identifies a green object and has the `(x, y)` coordinates from the depth camera, it should publish this information using its publisher. 

Now, you need to subscribe to your `eye_node` inside `nav_node`. You can use the tutorial from before to write a basic subscriber, making sure your topic name and message type are correct. In the callback inside `nav_node`, you will need to do _something_ with the point message you receive.

❓ How can you use the navigation functionality with the point you are getting? How will you need to change/adapt the point message type?

# Putting it together

## Launch files

Launch files are useful scripts that tell ROS2 to open multiple nodes. In fact, you've already been using some with `ros2 launch`, such as when you open a world file in Gazebo. 

Your main function in `eye_node` requires the `nav_node` to be running, so instead of using `ros2 run` twice, you will create a single launchfile to do both at the same time.

Launchfiles are stored in a `launch` folder, which should be inside your `ros2_ws/src/eye_node` folder. You can use `mkdir launch` from the terminal when you're inside that folder to create it. Create the file by running `touch mt3.launch.py` inside the `launch` folder, then run `chmod a+x mt3.launch.py`. 

Open that file. You should use the [launchfile tutorial](https://docs.ros.org/en/humble/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) to populate this file with code. 

**Hints:**
1. In their example they are launching 3 nodes, whereas you will only need to launch 2
2. The "executable" name is the same as the file/node name
3. You don't need to perform any remapping - but it's helpful to understand this as you may need it later

Add the line `<exec_depend>ros2launch</exec_depend>` to your `eye_node`'s `package.xml` file. Edit your `setup.py` file to include the lines: 
* `import os`
* `from glob import glob`

Change the `data_files` variable in `setup.py` to include `(os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py'))` (this [Stack Overflow](https://stackoverflow.com/questions/79109423/ros2-launch-error-when-installing-my-package) may help make this clearer). This tells ROS2 where to look for your launch files. 

Now, `cd ~/ros2_ws` and `colcon build`, `source install/setup.bash`. 

Run the launchfile using the following syntax: `ros2 launch **name_of_package** **name_of_launch_file**`. 

# On the real robot
## Part 1: make a map
Before you can run your code on the real robot, you'll need to <del>make a map of the arena</del> use the arena map [here](https://github.com/RobotTeaching/COMP4034/tree/main/maps) and decide on some sensible waypoints to traverse the map.
 Turn on your robot, place it in the arena (do **not** start mapping before your robot is in the arena), and run: `ros2 launch turtlebot3_cartographer cartographer.launch.py`. You should see `rviz` open. 

❗**When on a real robot, we are removing `use_sim_time:=True` from the cartographer command❗**

Now, run teleop in another terminal and follow the process above to make your map of the arena. Don't forget to save it!

## Part 2: I still love green!
Your robot will need to detect the real green objects in the arena, but you'll remember that earlier we told you colours are always perfect in simulation and not so in real life. You will need to do some tuning on your colour detection for the objects in the arena before your code will work as expected.

# `eye_node.py`
```python
import rclpy
import math
from rclpy.node import Node
from geometry_msgs.msg import Quaternion, PointStamped
from sensor_msgs.msg import Image, CameraInfo
from nav_msgs.msg import Odometry
from cv_bridge import CvBridge
from tf2_ros import TransformListener, Buffer
from tf2_geometry_msgs import do_transform_point
import numpy as np
import cv2
import pyrealsense2 as rs

def quaternion_to_rpy(q: Quaternion):
    """
    Convert a quaternion into roll, pitch, and yaw (in radians).
    """
    x, y, z, w = q.x, q.y, q.z, q.w

    # Roll (x-axis rotation)
    sinr_cosp = 2 * (w * x + y * z)
    cosr_cosp = 1 - 2 * (x * x + y * y)
    roll = math.atan2(sinr_cosp, cosr_cosp)

    # Pitch (y-axis rotation)
    sinp = 2 * (w * y - z * x)
    if abs(sinp) >= 1:
        pitch = math.copysign(math.pi / 2, sinp)  # use 90 degrees if out of range
    else:
        pitch = math.asin(sinp)

    # Yaw (z-axis rotation)
    siny_cosp = 2 * (w * z + x * y)
    cosy_cosp = 1 - 2 * (y * y + z * z)
    yaw = math.atan2(siny_cosp, cosy_cosp)

    return roll, pitch, yaw

class ImageSubscriber(Node):
    
    def __init__(self):
        super().__init__('image_subscriber')
        self.tf_buffer = Buffer()
        self.tf_listener = TransformListener(self.tf_buffer, self)
        
        self.subscription_image = self.create_subscription(
            Image,
            '/camera_depth/image_raw',
            self.image_callback,
            10)
        
        self.subscription_dimage = self.create_subscription(
            Image,
            '/camera_depth/depth/image_raw',
            self.dimage_callback,
            10)
        
        self.subscription_int = self.create_subscription(
            CameraInfo,
            '/camera_depth/camera_info',
            self.ins_callback,
            10)

        self.subscription = self.create_subscription(
            Odometry,
            'odom',
            self.odom_callback,
            10)
        
        self.ins = None
        self.image = []
        self.dimage = []
        
        self.br = CvBridge()
        
        self.timer = self.create_timer(0.2, self.timer_callback)
    
    def odom_callback(self, msg):
        self.location = (msg.pose.pose.position.x, msg.pose.pose.position.y, msg.pose.pose.position.z)
        _, _, self.orientation = quaternion_to_rpy(msg.pose.pose.orientation)
    
    def ins_callback(self, data):
        self.ins = data
    
    def tf_from_cam_to_map(self):
        from_frame = 'camera_rgb_optical_frame'
        to_frame = 'map'
        
        now = rclpy.time.Time()
        
        try:
            tf = self.tf_buffer.lookup_transform(to_frame, from_frame, now, timeout=rclpy.duration.Duration(seconds=1.0))
            return tf
        except:
            return None
        
    def image_callback(self, data):
        #self.get_logger().info('Receiving video frame')
    
        current_frame = self.br.imgmsg_to_cv2(data, desired_encoding='bgr8')
        
        self.image = current_frame
        
    def dimage_callback(self, data):
        #self.get_logger().info('Receiving dvideo frame')
    
        current_frame = self.br.imgmsg_to_cv2(data, desired_encoding='passthrough')
        
        self.dimage = current_frame
        
    def timer_callback(self):
        current_frame = self.image
        if current_frame == []:
            return
        
        centroids = [] #from the rgb image
        depths = [] #from the depth image (pixel of centroid)
        
        hsv = cv2.cvtColor(current_frame, cv2.COLOR_BGR2HSV)

        # Do some vision processing here to get the centroids of any green objects
        # `centroids` should contain a list pixel points (x,y) for each green centroid
        # `depths' should contain a list of the corresponding depth at those pixel points
        
        
        if self.ins is None:
            return

        cameraInfo = self.ins

        _intrinsics = rs.intrinsics()
        _intrinsics.width = cameraInfo.width
        _intrinsics.height = cameraInfo.height
        _intrinsics.ppx = cameraInfo.k[2]
        _intrinsics.ppy = cameraInfo.k[5]
        _intrinsics.fx = cameraInfo.k[0]
        _intrinsics.fy = cameraInfo.k[4]
        _intrinsics.model = rs.distortion.none
        _intrinsics.coeffs = [i for i in cameraInfo.d]

        points_3d = [rs.rs2_deproject_pixel_to_point(_intrinsics, centroids[x], depths[x]) for x in range(len(centroids))]
        
        point = PointStamped()
        point.header.frame_id = 'map'
        point.point.x = points_3d[0][0]
        point.point.y = points_3d[0][1]
        point.point.z = points_3d[0][2]

        tf = self.tf_from_cam_to_map()
        if tf == None: return #Exit function if tf failed.
        point_world = do_transform_point(point, tf)
        
        print(point_world.point.x, point_world.point.y)
        
        cv2.imshow("camera", current_frame)
        cv2.waitKey(1)

def main(args=None):
    rclpy.init(args=args)
    image_subscriber = ImageSubscriber()
    rclpy.spin(image_subscriber)
    image_subscriber.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()