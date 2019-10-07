
# Debugging ros2_control_parameter_server
1. Debug build the package `colcon build --cmake-args="-DCMAKE_BUILD_TYPE=DEBUG" --packages-select ros2_control_parameter_server`
2. Use the following **launch.json**. The **launch.json** should be found in the **.vscode** folder. This launch file assumes that your **.vscode** folder is in `src/ros2_control_parameter_server/.vscode`
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug param_lister",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/../../install/${workspaceFolderBasename}/lib/${workspaceFolderBasename}/param_server_exec",
            "args": ["${workspaceFolder}/../lobot_simulation/config/params.yaml"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [
                {
                    "name": "LD_LIBRARY_PATH",
                    "value": "/opt/ros/dashing/opt/yaml_cpp_vendor/lib:/opt/ros/dashing/opt/rviz_ogre_vendor/lib:/usr/lib/x86_64-linux-gnu/gazebo-9/plugins:/opt/ros/dashing/lib:${workspaceFolder}/../../install/parameter_server_interfaces/lib:${workspaceFolder}/../../install/controller_parameter_server/lib:${workspaceFolder}/../../install/ros2_control_parameter_server/lib"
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
3. Attach breakpoints
 ![config](images/breakpoint_param_server.png)
4. Launch the debugger
 ![config](images/debug_param_server.png)
5. Call the necessary service to get the program to hit the breakpoint
 ![config](images/run_service_param_server.png)