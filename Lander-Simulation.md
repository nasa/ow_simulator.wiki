Table of Contents
=================

* [Introduction](#introduction)
* [Dynamics and Kinematic Modeling](#dynamics-and-kinematic-modeling)
* [Lander Activities](#lander-activities)
  * [Table of Arm Activities](#table-of-arm-activities)
  * [Table of Mast Activities](#table-of-mast-activities)
  * [Table of Sample Dock Activities](#table-of-sample-dock-activities)
* [Robotic Arm](#robotic-arm)
  * [ROS Actions for Arm](#ros-actions-for-arm)
    * [ArmMoveJoint](#arm-move-joint)
  * [ROS Services for Arm](#ros-services-for-arm)
  * [Force Torque Sensor](#force-torque-sensor)
* [Mast Pan/Tilt Head](#mast-pantilt-head)
  * [Lights](#lights)
  * [Cameras](#cameras)
* [Power System](#power-system)
  * [Power System Node](#power-system-node)

# Introduction

The OceanWATERS lander model features an antenna mast with a stereoscopic
camera pair that can pivot up-down and left-right, a 6-degree-of-freedom (DOF)
robotic arm that ends in a three-pronged end-effector selector, and a sample
dock for collecting scooped material.

The simulated lander is modeled after the design developed by JPL for the
proposed [Europa Lander Mission \[SDT2016\]](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/).
The lander model is simulated in Gazebo, with kinematic and dynamic properties
specified in Gazebo’s URDF (Unified Robotic Description Format) representation.
Lander URDF definition files are located in `ow_lander/urdf`.

# Dynamics and Kinematic Modeling

The underlying path-planning tool used in the simulator is
[MoveIt](https://moveit.ros.org), a ROS package. MoveIt has several in-built motion
planning algorithms. We have chosen the Rapidly-exploring Random Tree (RRT)
algorithm for OceanWATERS. RRT particularly suits our specific application
because the motion of the OceanWATERS lander arm is expected to be slow, and the
expected component velocities are low. This means that dynamics effects would
have a relatively low impact on the overall motion and forces. RRT\*, a
variant of RRT achieves *asymptotic optimality*, which means that an *optimal*
solution will be found with a probability approaching one. RRT\* is applicable
to systems with simple dynamics, as it relies on the ability to connect any pair
of states with an optimal trajectory. RRT\* is more computationally intensive
and, for this reason, it is used only for planning the sample delivery and
grinding motion, in order to have consistent solutions among different service
calls. For the other planning services, RRTConnect is used.

TODO: guarded move uses it too

The arm and the mast pan-tilt unit are actuated by controllers using a kinematic
model. Arm joints are controlled by a proportional-derivative-integral (PID)
effort-based controller. For each arm activity, planning is performed using
MoveIt with targets given in *joint space*, *Cartesian space* or a combination
of both. The select MoveIt planner generates a list of waypoints representing
the trajectory that needs to be followed to get from the current state of the
arm to the desired state. Each waypoint has a list of positions, velocities and
accelerations for all joints involved in the current arm activity. The generated
trajectory is then sent to the `effort_controller/JointTrajectoryController`
for execution.

When planning an arm trajectory, MoveIt considers a simplified collision
model to avoid interference with the lander body parts, as well as the masses
and inertia of the rigid links. When executing a trajectory, Gazebo simulates
both the kinematics and dynamics of the arm using Open Dynamics Engine (ODE).

# Lander Activities

The different subsystems on-board the OceanWATERS lander can be commanded via
*ROS Actions* and *ROS Services*; however, support for the ROS Service lander
activities has been discontinued, and their usage is deprecated. The activities
are summarized in the following tables.

TODO: move all tables below introduction of lander components, remove services collumn

## Table of Arm Activities
| Arm Activities          | Description                                                                        | ROS Action Client Scripts<br />(in `ow_lander/scripts`)  | ROS Service<br />(deprecated) |
| :--                     | :--                                                                                | :--                                                | :--                      |
| Deliver Sample          | Deliver samples to the Sample Transfer Dock.                                       | `deliver_action_client.py`                         | `/arm/deliver_sample`    |
| Dig Circular            | Dig out excavated or loose material with the scoop performing a circular motion.   | `dig_circular_action_client.py`                    | `/arm/dig_circular`      |
| Dig Linear              | Dig out excavated or loose material with the scoop performing a linear motion.     | `dig_linear_action_client.py`                      | `/arm/dig_linear`        |
| Discard Sample          | Discard tailing.                                                                   | `grind_action_client.py`                           | `/arm/grind`             |
| Grind                   | Use excavation tool (grinder) to grind hard ice and create a trench.               | `guarded_move_action_client.py`                    | `/arm/guarded_move`      |
| Guarded Move            | Motion to detect ground near the lander.                                           | `stop_action_client.py`                            | `/arm/stop`              |
| Stow                    | Bring the arm to a stowed configuration that does not consume any power.           | `stow_action_client.py`                            | `/arm/stow`              |
| Unstow                  | Bring the arm to a default ready/safe configuration.                               | `unstow_action_client.py`                          | `/arm/unstow`            |

## Table of Mast Activities
| Mast Activities         | Description                                                                        | ROS Action Client                   | ROS Service<br />(deprecated) |
| :--                     | :--                                                                                | :--                                 | :--                      |
| Antenna Pan Tilt        | Pan and tilt the antenna mast to provided positions.                               | `antenna_pan_tilt_action_client.py` | N/A                      |
| Mast Lights             | Change the intensity of each of the lander mast lights.                            | In Development                      | `/lander/light`          |

## Table of Sample Dock Activities
| Sample Dock Activities  | Description                                                                        | ROS Action Client                     | ROS Service<br />(deprecated) |
| :--                     | :--                                                                                | :--                                   | :--                      |
| Sample Ingest           | Ingests sample contained inside the sample dock.                                   | `dock_ingest_sample_action_client.py` | N/A                      |

# Robotic Arm

The OceanWATERS lander arm is designed to acquire icy subsurface samples near
the vicinity of the lander. The design of the lander arm consists of a
6-degree-of-freedom (DOF) manipulator with multiple end-effector tools for
subsurface sample acquisition. Currently, a notional sample excavation tool and
sample collection tool have been implemented. The trench excavation tool is
modeled as a conventional grinder, which is capable of creating trenches in
solid icy materials at depths greater than 10 cm. The sample collection
tool, modeled after the Phoenix Mars Lander Robotic Arm (PML RA) scoop, is
responsible for removing unwanted excavated trench material or loose surface
material, collecting samples at a target depth, and transferring those samples
to the Sample Transfer Dock (see Figure 3).

<img src="media/lander_links.jpg"/>

**Figure 1** *A: Shoulder link, B: Proximal link, C: Distal link, D: Wrist link,
E: Hand link, F: Scoop link, G: Grinder link, a: Sample Transfer Dock*

The lander arm is a 6 DOF arm with 7 links and 6 revolute joints. The 7 links
are shoulder, proximal, distal, wrist, hand, scoop and grinder (A to G in
**Figure 1**). The 6 joints are shoulder pitch, shoulder yaw, proximal pitch,
distal pitch, hand yaw and scoop yaw. The grinder link is fixed to the hand in
the simulation, although it could be considered to rotate about its longitudinal
axis.

The arm can be programmed to move the end-effectors along particular directions
and orientations to excavate and acquire samples. All arm operations can be seen
listed above in the [Table of Arm Activities](#table-of-arm-activities).

The arm motion planning for each arm activity currently has two implementations,
one using _ROS Services_ and the using _ROS Actions_. However, Support for ROS
arm services has been deprecated, and will no longer receive support, so using
their _ROS Action_ counterparts is encouraged.

## ROS Actions for Arm

With ROS actions one can dynamically interact with the arm while performing any
of the above mentioned tasks and also receive real-time feedback about the
end-effector's position. The
[autonomy package](https://github.com/nasa/ow_autonomy) uses the ROS Action
versions of arm operations exclusively. These actions may be exercised at the
command line using the sample client scripts provided in `ow_lander/scripts`.

You can use `-h|--help` to see arguments and their defaults. For example:
```
./dig_circular_action_client.py --help
```
Arguments must be specified in the order they are listed in the help message.
For all arguments not specified their default value will be used.

### ArmMoveJoint

_**Important Note**: Use of this script/action can cause the arm to collide with
the lander body and/or the terrain. Some, but not all, invalid motions will be
denied by the motion planner (e.g. self-collision of the arm). Use this
operation with extreme caution as it can break the simulation._

The `ArmMoveJoint` action commands a specified arm joint.  Its action
client script accepts three arguments: `relative`, `joint index`, and
`joint angle`. `relative` is a Boolean argument which when true moves
the joint relative to its the current position rather than an absolute
location.  `joint index` can take values from 0 to 5 which specify arm
joints as follows.

```
  0:j_shou_yaw
  1:j_shou_pitch
  2:j_prox_pitch
  3:j_dist_pitch
  4:j_hand_yaw
  5:j_scoop_yaw
```

`joint angle` is the desired position of the joint given in radians.

Examples:

Move the shoulder yaw joint to 0.5 radians:

```bash
python3 arm_move_joint_client.py False 0 0.5
```

Move the shoulder pitch joint 0.5 radians from its current position:

```bash
python3 arm_move_joint_clienet.py True 1 0.5
```

**Note**: The remaining arm actions are to be documented.

## ROS Services for Arm

TODO: remove services section, but keep mention of lander lights service

_**Note**: Control of the lander via ROS Services has been deprecated in favor
of ROS Actions. The ROS Service versions still remain available to the user, but
will no longer be supported. It is encouraged that the user switch their use
case(s) to ROS Actions at their earliest convenience._

While the OceanWATERS simulation is running, arm services can be listed with:

`rosservice list /arm`

and their arguments can be displayed using the `args` command. For example, to
display the arguments for the service `/arm/grind` call

`rosservice args /arm/grind`

While MoveIt provides solution to the planning problem, the definition of the
problem is done using the ROS Python API. Python scripts are written and stored
in the ow_lander>config folder. Every time a service is called, the
corresponding script runs and provides MoveIt with the motion planning problem
to be solved.

The ROS services have specific parameters to be set in their message fields.
The meaning of these message fields is specified in each of the .srv files, as
line comments, in the ow_lander>srv folder.

There are two ways to call the ROS services:
* from RQT>Service Caller by selecting the desired service from the menu and specifying the message fields value, or
* from terminal by with the `rosservice call` command. For instance, for dig_circular, a feasible command is:

`rosservice call /arm/dig_circular True 0 0 0 0 0 False`

These ROS Services are useful for interactively testing, observing, and
demonstrating the arm operations, but because they are inherently synchronous
and _blocking_, they do not support reactive autonomy.

## Force Torque Sensor

The arm has been equipped with an F/T sensor that measures forces and torques
that is applied on the *distal pitch joint* (highlighted below in red):

<img src="media/ft_sensor_dist_pitch.png" width="300px"/>

The F/T sensor publishes its readings on the `/ft_sensor_dist_pitch` topic at a
default rate of 200Hz. To view these readings simply execute the following command:

```bash
rostopic echo /ft_sensor_dist_pitch
```

Each reading is represented as [geometry_msgs/WrenchStamped](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/WrenchStamped.html)
message.  All the values are expressed in reference to the child link of distal
pitch joint which is _l_wrist_. The lander itself relies on readings of the F/T
sensor when carrying some of its operations such as the guarded move activity.

Each reading is represented as [geometry_msgs/WrenchStamped](http://docs.ros.org/en/noetic/api/geometry_msgs/html/msg/WrenchStamped.html)
message.  All the values are expressed in newton-metre with reference to the
child link of distal pitch joint which is *l_wrist*.  The lander itself relies
on readings of the F/T sensor when carrying some of its operations such as the
guarded move activity.

# Mast Pan/Tilt Head

A high gain antenna is mounted on a pan/tilt head. The antenna is designed to
cover the full sky. It is possible to point the antenna at a particular
direction in the sky using the pan and tilt position controller. An example to
directly control the antenna pan and tilt is:

```
rostopic pub /ant_tilt_position_controller/command std_msgs/Float64 "data: 0.5"
rostopic pub /ant_pan_position_controller/command std_msgs/Float64 "data: 0.5"
```

## Lights

The lander has two spotlights on the top two corners of the antenna. The light
intensity can be individually adjusted for each spotlight using the ROS Service
`/lander/light`. The `name` argument accepts either `"left"` or `"right"` and
the `intensity` argument must be in the inclusive range of 0.0 and 1.0.

The following would set both spotlights to 50% intensity.

```
rosservice call /lander/light right 0.5
rosservice call /lander/light left 0.5
```

### Further Reading

For a better understanding of the illumination model used for both environment
lights and lander lights, refer to the [Illumination section](https://github.com/nasa/ow_simulator/wiki/Environment-Simulation#illumination).

## Cameras

The final step in the visual simulation pipeline is a camera simulation. Once
images are rendered from the point of view of lander cameras, they are
post-processed to simulate the characteristics of a digital camera.
Specifically, the lander cameras are modeled after the Mars Science Laboratory
(MSL) Mastcam-34 camera and have the following specifications:

* 34 mm focal length (21° x 15° FOV)

* f/8 lens

* ISO 130<sup>1</sup>

The camera simulation is implemented as a Gazebo plugin, which uses a GLSL
shader to generate the final rendered image. The plugin is used to simulate each
of the stereo cameras on the lander.  Specifically, they are Gazebo Multicameras
and simulate two monocular cameras that can be simultaneously triggered by
either the left or right camera.  The plugin is also utilized by the camera in
`gzclient`, Gazebo’s GUI. Camera and image acquisition parameters are settable
via a number of ROS topics. Adjusting the settings on the `gzclient` camera is
an easy way to preview what the lander will see if you make the same adjustments
to its cameras.

<img src="media/IRGCameraSimPlugins_render_pipeline.png" />

*Camera image acquisition pipeline model.*

The various steps involved in producing the final rendered camera image are
illustrated in Figure 3. The circles between the rectangles represent the steps
performed by our camera simulation.

The following ROS topics can be used to customize camera behavior. Camera
specific parameters (`energy_conversion`, `read_noise`, `shot_noise`, and
`adc_bits`) default to emulate MSL Mastcam-34 properties. The default exposure
is tuned to capture a properly exposed image in daylight on Europa. Sensor gain
and gamma default to having no effect.

| ROS topic                                                                                             | Default Value | Units        |
| ---                                                                                                   | ---           | ---          |
| /gazebo/plugins/camera_sim/exposure <br> /gazebo/plugins/camera_sim/gui/exposure                      | 0.05          | seconds      |
| /gazebo/plugins/camera_sim/energy_conversion <br> /gazebo/plugins/camera_sim/gui/energy_conversion    | 0.005         | pixel value* per f-number lux second |
| /gazebo/plugins/camera_sim/read_noise_std_dev <br> /gazebo/plugins/camera_sim/gui/read_noise_std_dev  | 0.8           | pixel value* |
| /gazebo/plugins/camera_sim/shot_noise_coeff <br> /gazebo/plugins/camera_sim/gui/shot_noise_coeff      | 0.3           | n/a          |
| /gazebo/plugins/camera_sim/gain <br> /gazebo/plugins/camera_sim/gui/gain                              | 1.0           | n/a          |
| /gazebo/plugins/camera_sim/gamma <br> /gazebo/plugins/camera_sim/gui/gamma                            | 1.0           | n/a          |
| /gazebo/plugins/camera_sim/adc_bits <br> /gazebo/plugins/camera_sim/gui/adc_bits                      | 12.0          | n/a          |

\* pixel values are integers in the interval [0, 2<sup>adc_bits</sup> - 1]

Converting light energy to sensor signal is a complex electronic process that
will be slightly different in each camera model. Since the details of the energy
conversion process may not be readily available for specific sensors or cameras,
we represent it with one settable value called `energy_conversion`. A gamma
adjustment is not found in digital cameras, but we include it as a convenient
way to adjust what is seen in `gzclient`. The bit-depth of analog-to-digital
converter sampling is called `adc_bits`. Its effect will be invisible to the
human eye unless set very low (lower than 8), but it may have an effect on
computer image algorithms.

Any of these topics can be set while the simulation is running by issuing a
command such as:

`rostopic pub -1 /gazebo/plugins/camera_sim/exposure std_msgs/Float64 0.04`

Remember to insert gui/ into the topic name if you want to affect the gzclient
camera instead of the lander camera.

### Further Reading

For additional usage details, see `irg_open/irg_gazebo_plugins/src/IRGCameraSimPlugins/README.md`

# Power System

The lander is powered by a set of non-rechargeable lithium-ion battery packs to
perform all its operations.  Under the current operational requirements, the
battery pack is discharged completely at the end of a mission.  To support these
requirements, it is crucial to understand the behavior of the battery pack
system under different loading conditions and to capture its operation in the
form of a developed first-principles model. The model can then be used to
estimate the current health of the battery packs and predict end of discharge
and remaining useful life (RUL), i.e. time to reach the lowest usable voltage
based on future loading conditions.  _Note that the current integrated model
simulates a single cell. A battery pack model comprising multiple cells is
currently in development._

The modular Generic Software Architecture for Prognostics (GSAP) tool integrates
a battery model and a prognostics algorithm.  The prognostics algorithm employs
a Monte Carlo framework to simulate the battery model open loop until a set
lower threshold for state of charge is crossed.  State of charge (SOC) is
defined as the ratio of the available capacity Q(t) and the maximum possible
charge that can be stored in a battery.  The computationally efficient GSAP
models capture electrochemical processes in the battery, estimate accurately its
SOC, and predict battery voltage and temperature under different operating
conditions of the lander.  The prognostics algorithm output provides information
to the autonomy module based on which the lander can be commanded to perform
desired actions, based on the time of operation, SOC, RUL, the temperature of
the battery pack, etc.  Currently, there are limited reactionary measures taken
by the autonomy node based on power system feedback.

The SOC, RUL, and temperature values are published on ROS topics each time a new
average mechanical power output value is received from the lander.  The average
computing power and average power consumption from other lander functions such
as cameras and thermal systems are currently not included in the power
consumption estimates, so the power consumption parameter may need to be
adjusted by the user for more specific cases.  A mechanical to electrochemical
power conversion model has been implemented to realistically represent the power
requirements of the system.

Related faults may be injected to simulate power system failures or operations
in battery-constrained situations.  The types of faults and specific
descriptions of the scenarios they simulate can be found in the Fault Injection
and Modeling section of this user guide.

See [Appendix A](https://github.com/nasa/ow_simulator/wiki/Appendices) and \[Daigle2013\] for additional details.

## Power System Node

Using the battery model described above, the ROS node implementing the power
system takes into account the power used by joint actions, and it publishes
three topics:

| ROS topic                                  | Description                                                             |
|--------------------------------------------|-------------------------------------------------------------------------|
| `/power_system_node/state_of_charge`       | Median estimation of the current battery voltage level.                 |
| `/power_system_node/remaining_useful_life` | The current median prediction for time left until the end of discharge. |
| `/power_system_node/battery_temperature`   | The current best estimate of battery temperature.                       |

The topics are published each time a new average mechanical power output value
is received from the lander.  The average computing power and average power
consumption from other lander functions such as cameras and thermal systems are
currently not included in the power consumption estimates, so the power
consumption parameter may need to be adjusted by the user for more specific
cases. A mechanical to electrochemical power conversion model has been
implemented to realistically represent the power requirements of the system.

Faults may also be injected into the node described above to simulate power
system failures or operations in battery- constrained situations. The types of
faults and specific descriptions to the scenarios they simulate can be found in
the [Fault Injection and Modeling](https://github.com/nasa/ow_simulator/wiki/Fault-Injection-and-Modeling) section of the user guide.

--------------------------------------------------------------------------------

\[SDT2016\] [Europa Lander Science Definition Team
Report](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/)

\[Daigle2013\] M. Daigle and C. Kulkarni, “Electrochemistry based Battery
Modeling for Prognostics”, Annual Conference of the Prognostics and Health
Management Society (PHM 2013), October 2013, New Orleans, LA.
