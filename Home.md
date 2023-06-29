## Build
```
colcon build --symlink-install --packages-select nesfr_vr_tests
```

## Run
```
ros2 run nesfr_vr_tests nesfr_vr_dummy_state_machine.py --ros-args -r __ns:=/nesfr7_01
```