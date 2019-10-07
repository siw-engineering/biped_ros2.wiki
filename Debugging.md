# Debugging (Overview)
For examples, see [Gazebo debugging](DebugGazebo) or [Parameter server debugging](DebugParamServer)
1. Build the project in debug mode (select specific packages using `--packages-select` if necessary)
    `colcon build --cmake-args="-DCMAKE_BUILD_TYPE=DEBUG"`
2. Set breakpoints in VSCode by clicking to the left of the line number
3. Create launch configuration for debugging. Example below
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug robot_state_pub",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/../../install/${workspaceFolderBasename}/lib/${workspaceFolderBasename}/robot_state_publisher",
            "args": ["/home/pohzhiee/biped_ros2/src/lobot_description_ros2/robots/arm_standalone.urdf"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [
                {
                    "name": "LD_LIBRARY_PATH",
                    "value": "/usr/lib/x86_64-linux-gnu/gazebo-9/plugins:/opt/ros/dashing/lib:${workspaceFolder}/../../install/controller_manager/lib/"
                }
            ],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```
4. Change the `"program"` argument to match your executable
5. Add the paths of the libraries required by the executable to the linker path, which is the environment variable `LD_LIBRARY_PATH`. These paths are basically the path to the folders containing the necessary `.so` files. Paths are separated by a `:`
6. Run the debug configuration

# Debugging Gazebo Plugins
## Prerequisites
1. Disable linux kernel hardening by `echo 0 > /proc/sys/kernel/yama/ptrace_scope` or by modifying it in `/etc/sysctl.d/10-ptrace.conf`. See [here](https://stackoverflow.com/questions/19215177/how-to-solve-ptrace-operation-not-permitted-when-trying-to-attach-gdb-to-a-pro) or [here](https://blog.mellenthin.de/archives/2010/10/18/gdb-attach-fails-with-ptrace-operation-not-permitted/#comment-141535)

2. (Unsure) Install gazebo debug symbols `sudo apt install gazebo9-dbg`

3. Build the gazebo plugins using debug configuration to generate debug symbols. See Step 1 of general debugging.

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
6. Spawn the robot with the plugin
 ![step4](images/gazebo_debugging/step4.png)
 7. End result
 ![result](images/gazebo_debugging/result.png)