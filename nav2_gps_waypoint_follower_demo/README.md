# How to Run

This assumes you have husarion_ugv_ros package installed and built.

Build:

```bash
colcon build --packages-select nav2_gps_waypoint_follower_demo --symlink-install
```

Run:

```bash
source install/setup.bash
ros2 launch nav2_gps_waypoint_follower_demo gps_waypoint_follower.launch.py rviz_config:=$(ros2 pkg prefix nav2_gps_waypoint_follower_demo)/share/nav2_gps_waypoint_follower_demo/config/gps_nav.rviz
```
