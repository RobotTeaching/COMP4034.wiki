# FAQs

## Q1. Gazebo opens with an empty world and the robot doesn't appear. What should I do?

Wait until Gazebo has fully loaded the empty world (without the robot). Then press `Ctrl + C` in the terminal to stop it and run the launch command again.

## Q2. I am getting a segmentation fault or an error I don't recognise. Who should I ask?

First, ask a TA to look at it. If the TA can't resolve it either, scan the QR code and report it to the technical team.

## Q3. I'm seeing simple errors like "package not found" or packages not being detected. How do I fix this?

Rebuild the dev container:

1. Press `Ctrl + Shift + P` and select **Reopen Folder Locally**.
2. Press `Ctrl + Shift + P` again and select **Rebuild Without Cache**.

You can also use this fix whenever a new error appears that seems environment-related.

## Q4. rqt keeps crashing when I open the current topic. What should I do?

Close the image visualiser that is already open, then start a fresh one from the **Plugins -> Visualization -> Image View** menu.

## Q5. I can't see the "Reopen in Container" button in VS Code. What's wrong?

Make sure you have opened the correct directory in VS Code: `COMP4034 -> src`. The button only appears when VS Code is opened in the right folder.

## Q6. The package I just built won't run. What should I check?

1. Make sure the package is placed inside `ros2_ws/src`.
2. Go back to the workspace root with `cd ..` so you are in `ros2_ws`.
3. Run `colcon build` from there.

## Q7. Objects appearing in Gazebo (where they shouldn't)
If you reset Gazebo, you may find objects appearing where they shouldn't. This is caused by a cache error in Gazebo. Close Gazebo (`ctrl+c` In the terminal where Gazebo is running) then run:
1. `pkill -9 gzserver gzclient`
2. `rm -rf /tmp/gazebo*`

## Q7. Why is my robot “hallucinating” movements in RViz even though it’s stationary in real life?
 
Restart the robot while it is placed stationery on the box provided to your workstation, so odometry and IMU data initialise cleanly.
 
## Q8. Why is my robot drifting or not performing Task 1 correctly in real life?
 
Restart the robot while it is placed on top of the box provided so the sensors initialise without bias.
 
## Q9. Why are my robot’s motors misbehaving (e.g. working when turning but not when driving straight or backward, or only one motor working)?
 
The most common cause is that the speed your code is sending exceeds the threshold the motors can process. When commanded values are too high, some motors fail to register them and treat them as outliers, which leads to symptoms like:
 
1. Motors working when turning but not when moving straight or backward
2. One motor working while the other does not
 
**Fix:** Test using teleop with the speed reduced to 0.26, which is the maximum value the motors accept.
 
## Q10. How do I know whether the problem is the hardware or my code?
 
Run teleop at a speed of 0.26 or below:
 
1. **If the wheels work correctly**, the hardware is fine and the problem is in your code base, which is sending speed values above the motors’ limit. Cap the velocity commands in your code at 0.26.
2. **If the wheels still misbehave**, the issue is likely not the speed threshold, so to investigate hardware issue, ask for support.

## Q11. The Docker container fails to build or Gazebo window does not show up

This happens probably because another team is logged in and Docker does not allow multiple builds in parallel. Call a TA to restart the machine.  

---

> **Quick escalation guide:** See if the FAQs cover the issue, then ask a TA present, then scan the QR code to report it to the technical team.

