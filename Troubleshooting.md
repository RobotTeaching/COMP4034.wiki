
## Objects appearing in Gazebo (where they shouldn't)
If you reset Gazebo, you may find objects appearing where they shouldn't. This is caused by a cache error in Gazebo. Close Gazebo (`ctrl+c` In the terminal where Gazebo is running) then run:
1. `pkill -9 gzserver gzclient`
1. `rm -rf /tmp/gazebo*`
