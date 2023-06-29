## Build
```
colcon build --symlink-install --packages-select nesfr_vr_tests
```

## Run
```
ros2 launch nesfr_vr_tests nesfr_vr_tests.launch.py namespace:=nesfr7_01
```
### Run nodes individually
```
ros2 run nesfr_vr_tests nesfr_vr_dummy_state_machine.py --ros-args -r __ns:=/nesfr7_01
```
```
ros2 run nesfr_vr_tests nesfr_vr_dummy_nav_action_server.py --ros-args -r __ns:=/nesfr7_01
```

## Test from cli
```
ros2 action send_goal --feedback /nesfr7_01/navigate_to_pose nav2_msgs/action/NavigateToPose "{pose: {pose: {position: {x: 2.0, y: 3.0}}}}"
```