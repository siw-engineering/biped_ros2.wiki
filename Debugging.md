# Debugging
1. Build the project in debug mode (select specific packages using `--packages-select` if necessary)
    `colcon build --cmake-args="-DCMAKE_BUILD_TYPE=DEBUG"`
2. Set breakpoints in VSCode by clicking to the left of the line number
3. Create launch configuration for debugging. Example below
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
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
                    "value": "/usr/lib/x86_64-linux-gnu/gazebo-9/plugins:/opt/ros/dashing/lib"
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
5. Add the paths of the libraries required by the executable to the linker path, which is the environment variable `LD_LIBRARY_PATH`. Paths are separated by a `:`