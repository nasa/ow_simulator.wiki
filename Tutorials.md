Executing Services
------------------
Manually run a few ROS services which command the planning and execution of robotic arm
movements.

1. Launch OceanWATERS.
  ```
  cd oceanwaters_ws
  source devel/setup.bash
  roslaunch ow europa_terminator_workspace.launch
  ```

1. In the `rqt` window, on the bottom left, click on Service Caller.

1. From the Service Caller pulldown menu, select `/planning/arm/unstow`.
Press Call.

  `rqt` will become unresponsive. Watch the `unstow` maneuver being planned in the
  'rviz' 3D window. When it is finished, `rqt` will become responsive again.

1. From the Service Caller pulldown menu, select `/planning/arm/publish_trajectory`.
Set the `use_latest` boolean to `True`. Press Call.

  In both `gazebo` and `rviz` you can watch the `unstow` maneuver execute.

1. From the Service Caller pulldown menu, select `/planning/arm/grind`.
Set the `use_defaults` boolean to `True`. Press Call.

  `rqt` will become unresponsive. Watch the `grind` maneuver being planned in the
  'rviz' 3D window. When it is finished, `rqt` will become responsive again.

1. From the Service Caller pulldown menu, select `/planning/arm/publish_trajectory`.
Set the `use_latest` boolean to `True`. Press Call.

  In both `gazebo` and `rviz` you can watch the `grind` maneuver execute.

1. From the Service Caller pulldown menu, select `/planning/arm/dig_circular`.
Set the `use_defaults` boolean to `True`. Press Call.

  `rqt` will become unresponsive. Watch the `dig_circular` maneuver being planned in the
  'rviz' 3D window. When it is finished, `rqt` will become responsive again.

1. From the Service Caller pulldown menu, select `/planning/arm/publish_trajectory`.
Set the `use_latest` boolean to `True`. Press Call.

  In both `gazebo` and `rviz` you can watch the `dig_circular` maneuver execute.

Autonomy Demo
-------------
Run a ROS launch script which demonstrates the PLEXIL-based autonomy node
exercising common simulator functions.

1. Launch OceanWATERS.
  ```
  cd oceanwaters_ws
  source devel/setup.bash
  roslaunch ow europa_terminator_workspace.launch
  ```

1. Set up `rqt` to show images. In the `Image View` widget in `rqt` select
`/StereoCamera/left/image_raw` from the pulldown menu.

1. In a separate console, run the autonomy demo.
  ```
  cd oceanwaters_ws
  source devel/setup.bash
  roslaunch ow_autonomy autonomy_node.launch
  ```

1. Watch `rqt`, `rviz`, and `gazebo` as the lander plans and executes this
sequence of operations (it will take about 8 minutes):
  1. Brief landing site imaging: antenna tilts, pans in several iterations,
     taking pictures. The images should be visible in `rqt`.
  1. The arm is made ready using the `unstow` service.
  1. A `guarded_move` is performed in order to determine the height of the ground.
  1. A trench parallel to the arm is dug using the `grind` service. There will
     likely be no visual modification to the terrain; we need to work on that.
  1. Tailings are removed using `dig_circular`. There will be visible modification
     of the terrain.
  1. The arm is stowed using the `stow` service.

