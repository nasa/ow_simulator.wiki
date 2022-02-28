Table of Contents
=================

* [Executing Services](#executing-services)
* [Autonomy Demo](#autonomy-demo)

Executing Services
==================
Manually run a few ROS services which command the planning and execution of robotic arm
movements.

1. Launch OceanWATERS.
  ```bash
  cd oceanwaters_ws
  source devel/setup.bash
  roslaunch ow europa_terminator_workspace.launch
  ```

2. In the `rqt` window, on the bottom left, click on **Service Caller**.

3. From the Service Caller pulldown menu, select `/arm/unstow` as shown below and press _Call_.
<p align="center"><img src="./media/service_caller_unstow.png" width="40%" ></p>

4. Once you press _Call_ **rviz** will show you the planned trajectory. Then the lander arm will start
moving following the same trajectory shown rviz. The **Service Caller** window will be unresponsive until
the activity is complete. The following image shows a snapshot of **rviz** when _unstow_ is requested.

<p align="center"><img src="./media/rviz_unstow.png" width="40%" ></p>

5. From the Service Caller pulldown menu, select `/arm/grind`.
Set the `use_defaults` boolean to `True`. Press Call.

  `rqt` will become unresponsive. Watch the `grind` maneuver being planned in the
  'rviz' 3D window and executed in the simulator. Once the maneuver it is finished, `rqt` will become
  responsive again.

7. From the Service Caller pulldown menu, select `/arm/dig_circular`.
Set the `use_defaults` boolean to `True`. Press Call.

  `rqt` will become unresponsive. Watch the `dig_circular` maneuver being planned in the
  'rviz' 3D window and executed in the simulator. Once the maneuver it is finished, `rqt` will become
  responsive again.

Autonomy Demo
=============
Run a ROS launch script which demonstrates the PLEXIL-based autonomy node
exercising common simulator functions.

1. Do the following setup if needed.  We suggest putting these lines (substituting the correct pathnames) in your shell init file, e.g. `.bashrc`, so that they never need repeating.  Note that these commands are part of the [installation instructions for GSAP and PLEXIL](https://github.com/nasa/ow_simulator/blob/master/oceanwaters/doc/setup_dev_env.md).

   ```
   export GSAP_HOME=/home/<username>/gsap
   export PLEXIL_HOME=/home/<username>/plexil
   source $PLEXIL_HOME/scripts/plexil-setup.sh
   ```

2. Launch OceanWATERS.
  ```
  cd oceanwaters_ws
  source devel/setup.bash
  roslaunch ow europa_terminator_workspace.launch
  ```

3. Set up `rqt` to show images. In the `Image View` widget in `rqt` select
`/StereoCamera/left/image_raw` from the pulldown menu.

4. In a separate console, run the autonomy demo.
  ```
  cd oceanwaters_ws
  source devel/setup.bash
  roslaunch ow_plexil ow_exec.launch plan:="Demo.plx"
  ```

5. Watch `rqt`, `rviz`, and `gazebo` as the lander plans and executes this
   sequence of operations (it will take about 8 minutes):
   1. Brief landing site imaging: antenna tilts, pans in several iterations,
      taking pictures. The images should be visible in `rqt`.
   2. The arm is made ready using the `unstow` service.
   3. A `guarded_move` is performed in order to determine the height of the ground.
   4. A trench parallel to the arm is dug using the `grind` service. There will
      likely be no visual modification to the terrain; we need to work on that.
   5. Tailings are removed using `dig_circular`. There will be visible modification
      of the terrain.
   6. The arm is stowed using the `stow` service.
