Table of Contents
=================

* [Executing Actions](#executing-actions)
* [Autonomy Demo](#autonomy-demo)

Executing Actions
==================
This tutorial will teach how to call ROS actions from the command line, how to
pass parameters to them, and how to interpret their console output.

1. First we must launch OceanWATERS.
    ```bash
    cd oceanwaters_ws
    source devel/setup.bash
    roslaunch ow europa_terminator_workspace.launch
    ```

2. An action client script enables the user to execute a ROS action from the
terminal. All action client scripts are located in
`ow_simulator/ow_lander/scripts/`.

3. Ready another terminal to call an action script.
    ```bash
    cd oceanwaters_ws
    source devel/setup.bash
    cd src/ow_simulator/ow_lander/scripts
    ```

## Calling Actions from Command Line

4. Unstow the arm using an action client. In the second terminal, type
    ```bash
    ./unstow_action_client.py
    ```
    Once the script is called, in **rviz** you will see a transparent rendering of
    OceanWATERS arm pivot outward. This shows the planned path. Another transparent
    rendering of the arm will follow after it, this represents the actual pose of
    the arm in the simulation and should match pose you see in the Gazebo window.
    <p align="center"><img src="./media/rviz_unstow.png" width="40%" ></p>
    The OceanWATER arm should end in the following pose.
    <p align="center"><img src="./media/gazebo_unstow.png" width="40%" ></p>

5. At this point it would be good to familiarize yourself with the command line
arguments of the various action client scripts. You can view their argument list
by calling the scripts with either the `--help` or `-h` flag. Try this out on
the Grind action client.
    ```bash
    ./grind_action_client.py --help
    ```
    You should see something like the following output
    ```bash
    usage: grind_action_client.py [-h] [x_start] [y_start] [depth] [length] [parallel] [ground_position]

    positional arguments:
      x_start          X coordinate of grinding starting point (default: 1.65)
      y_start          Y coordinate of grinding starting point (default: 0.0)
      depth            Desired depth (default: 0.05)
      length           Desired length (default: 0.6)
      parallel         If True, resulting trench is parallel to arm. If False, perpendicular to arm (default: True)
      ground_position  Z coordinate of ground level in base_link frame (default: -0.155)

    optional arguments:
      -h, --help       show this help message and exit
    ```
    Each of the positional arguments for action client scripts are optional and if
    they are not provided, the default value will be used.

6. Try calling the grind action using its action client script.
    ```bash
    ./grind_action_client.py
    ```
    Since no arguments were provided, all grind action parameters will be set to
    their default values.
    You should now see the OceanWATERS arm point its grinder end-effector downward,
    and grind out a rectangular trench directly in front of it.
    <p align="center"><img src="./media/gazebo_grind.png" width="40%" ></p>
    **NOTE** The terrain will not change in appearance following a grind, this is
    expected.

## Calling Action Clients with Parameters

7. Now try calling the dig linear action, but this time lets pass our own
parameters to the action by calling the action client script with arguments.
Since the arguments are positional, this requires typing out all arguments up to
and including the ones you wish to change. So say we want to dig in the default
position (which matches where the grinder just ground out a trench), but we want
to perform a more shallow dig. The help message for dig linear tells us what
default values to use.
    ```bash
    usage: dig_linear_action_client.py [-h] [x_start] [y_start] [depth] [length] [ground_position]

    positional arguments:
      x_start          X coordinate of trenching starting point (default: 1.46)
      y_start          Y coordinate of trenching starting point (default: 0.0)
      depth            Desired depth (default: 0.01)
      length           Desired length (default: 0.1)
      ground_position  Z coordinate of ground level in base_link frame (default: -0.155)

    optional arguments:
      -h, --help       show this help message and exit
    ```
    So to keep `x_start` and `y_start` their default value, but change the value of
    `depth` we would type
        ```bash
        ./dig_linear_action_client.py 1.46 0.0 0.005
        ```
    This should result in a dig linear at half the default depth.
    <p align="center"><img src="./media/gazebo_dig_linear.png" width="40%" ></p>

## Action Client Output

8. The following is an example output of the dig linear action client call from
the previous step.
    ```bash
    [INFO] [1654729404.375859, 0.000000]: Requested x_start value: 1.46
    [INFO] [1654729404.376364, 0.000000]: Requested y_start value: 0.0
    [INFO] [1654729404.376745, 0.000000]: Requested depth value: 0.005
    [INFO] [1654729404.377104, 0.000000]: Requested length value: 0.1
    [INFO] [1654729404.377601, 1916525876.357500]: Requested ground_position value: -0.155
    [INFO] [1654729460.998058, 1916525932.830000]: Result: final:
      x: 2.2402713678688646
      y: -0.011772406650352382
      z: -7.0485424306713025
    ```
    First the action client will print the parameters it will pass to the action,
    then the script will block until the action completes. When it does complete
    it will print the result, which is a vector called `final` that gives the final
    XYZ position of the end-effector.

Autonomy Demo
=============
Run a ROS launch script which demonstrates the PLEXIL-based autonomy node
exercising common simulator functions.

1. Do the following setup if needed.  We suggest putting these lines
(substituting the correct pathnames) in your shell init file, e.g. `.bashrc`,
so that they never need repeating.  Note that these commands are part of the
[installation instructions for GSAP and PLEXIL](https://github.com/nasa/ow_simulator/blob/master/oceanwaters/doc/setup_dev_env.md).
   ```bash
   export GSAP_HOME=/home/<username>/gsap
   export PLEXIL_HOME=/home/<username>/plexil
   source $PLEXIL_HOME/scripts/plexil-setup.sh
   ```

2. Launch OceanWATERS.
    ```bash
    cd oceanwaters_ws
    source devel/setup.bash
    roslaunch ow europa_terminator_workspace.launch
    ```

3. Set up `rqt` to show images. In the `Image View` widget in `rqt` select
`/StereoCamera/left/image_raw` from the pulldown menu.

4. In a separate console, run the autonomy demo.
    ```bash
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
