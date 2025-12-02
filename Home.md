Welcome to the COMP4034 wiki! We will be using this space as a "lab book" - a set of exercises for you to work through to learn how to control the TurtleBot with ROS2. We call these exercises "minitasks". There are three minitasks that you should complete so that you are ready for the release of the final coursework. 

## Using ROS in the labs (Docker quick-start guide)
The lab machines in B85 use a Docker image to run ROS2 Humble on Ubuntu 22.04. To get the Docker image working, you need to do the following:
1. Find the `COMP4034/src` folder on the lab machine
2. Open a terminal at that location 
3. Type `code .` into that terminal
4. Once VSCode has opened, go back to the terminal and type `xhost +local:docker`
5. Go to VSCode, press `ctrl+shift+p` on your keyboard, then search for "Dev Containers: Rebuild and Reopen in Container" 

Your VSCode is now running the Docker container. To use ROS2, you will need to use a terminal **inside** VSCode (e.g. go to `View > Terminal`). The root of this workspace (e.g. the thing at the start of the terminal command line) should say `ros2_ws`. The basics of using this environment are:
* You should put your code, such as the files you clone from this GitHub, into `ros2_ws/src`
* You should build your code from the root directory, **only run `colcon build` from `ros2_ws`**
* Once your code is built, you need to run `source install/setup.bash` from `ros2_ws`
* You should run your code (e.g. using `ros2 run ...`) from the root directory (`ros2_ws`)

## Using ROS outside of the labs
We **strongly** recommend you set up an installation of ROS on your own machine, since B85 is only available during your timetabled lab slots. This will allow you to work on your code in simulation, before you try it on the real robots in the lab. You can use the page "ROS on your own machine" as a guide.

## Suggested working order
We suggest you work through the lab book in the following order:
1. [[ROS2 basics]]
1. [[Using git in this module]]
1. [[Minitask 1]] - publish, subscribe, and go!
1. [[Minitask 2]] - robot behaviours
1. [[Minitask 3]] - robot vision and navigation

## Objects appearing in Gazebo (where they shouldn't)
If you reset Gazebo, you may find objects appearing where they shouldn't! This is due to a cache error in Gazebo. Please close Gazebo (`ctrl+c` in the command line) then run:
1. `pkill -9 gzserver gzclient`
2. `rm -rf /tmp/gazebo*`

## IMPORTANT: Lab safety
You need to observe lab safety procedures at all time. Students who do not follow lab safety will be asked to leave the lab, which may impact their grade. If you have any questions about safety, just ask a lab demonstrator. The key points are:
* Keep walkways clear (tuck bags and cables away)
* No food and drink in the lab
* Put your robot on the box before turning it on
* Be aware of people and robots moving around you
* Alert other arena users before stepping in 
* Keep long hair and clothes away from moving parts 
* Do not hot plug batteries (i.e. turn your robot off via the switch before unplugging)
* LiPos should be taken from the "charged" bag, and put into the "discharged" bag after use

## Discussions tab
We invite you to use the Discussions tab (in the same bar as the Wiki tab) to discuss issues relating to your work on the practical lab tasks. TAs will routinely monitor this tab to pick up questions - and if you have a question, it's likely another classmate does too, so don't be afraid to ask! Please also answer each other's questions. We will also use your questions and answers to build an FAQ for this module.

## COMP4034 Quote Book 
"That's not an error, that's how you know it's working!" - Adrian