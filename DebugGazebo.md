# Debugging Gazebo Plugins
## Prerequisites
1. Disable linux kernel hardening by `echo 0 > /proc/sys/kernel/yama/ptrace_scope` or by modifying it in `/etc/sysctl.d/10-ptrace.conf`. See [here](https://stackoverflow.com/questions/19215177/how-to-solve-ptrace-operation-not-permitted-when-trying-to-attach-gdb-to-a-pro) or [here](https://blog.mellenthin.de/archives/2010/10/18/gdb-attach-fails-with-ptrace-operation-not-permitted/#comment-141535)

2. (Unsure) Install gazebo debug symbols `sudo apt install gazebo9-dbg`

3. Build the gazebo plugins using debug configuration to generate debug symbols. See Step 1 of general debugging. E.g.
`colcon build --packages-select ros2_control_gazebo --cmake-args="-DCMAKE_BUILD_TYPE=DEBUG"`
## Steps

1. Set up the configuration which attaches gdb to a gzserver process
 ![config](images/gazebo_debugging/config.png)
2. Launch gazebo with the basic plugins (from gazebo_ros_pkgs) enabling us to spawn the robot later
 ![step1](images/gazebo_debugging/step1.png)
3. Launch the debugger, and attach to the gzserver process
 ![step2](images/gazebo_debugging/step2.png)
4. (Optional) Launch the parameter server
 ![step3](images/gazebo_debugging/step3.png)
5. Set the necessary breakpoints in your plugin
6. Spawn the robot containing the plugin (the plugin is declared in the urdf, so when spawning the urdf the plugin will be loaded as well)
 ![step4](images/gazebo_debugging/step4.png)
 7. End result
 ![result](images/gazebo_debugging/result.png)