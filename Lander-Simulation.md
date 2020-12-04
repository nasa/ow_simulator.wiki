### Dynamics and Kinematic Modeling

The OceanWATERS lander is modeled after the design developed by JPL for the
proposed Europa Lander Mission \[SDT2016\]. The lander model is simulated in
Gazebo, with kinematic and dynamic properties specified in Gazebo’s URDF
(Unified Robotic Description Format) representation. Lander URDF definition
files are located in ow\_lander/urdf.

The underlying path-planning tool used in the simulator is
[MoveIt](https://moveit.ros.org), a ROS package. MoveIt has
several in-built motion planning algorithms. We have chosen the
Rapidly-exploring Random Tree (RRT) algorithm for OceanWATERS. 
RRT particularly suits our specific application because the motion 
of the OceanWATERS lander arm is expected to be slow, and the
expected component velocities are low. This means that dynamics effects would
have a relatively low impact on the overall motion and forces. RRT\*, an
extension of RRT achieves *asymptotic optimality*, which means that an *optimal*
solution will be found with a probability approaching one. RRT\* is applicable
to systems with simple dynamics, as it relies on the ability to connect any pair
of states with an optimal trajectory. RRT\* is more computationally intensive and, 
for this reason, it is used only for planning the sample delivery, in order to have
consistent solutions among different service calls. For the other planning services, 
RRTConnect has been selected. 

The arm and the mast pan-tilt unit are actuated by controllers using a kinematic
model. Arm joints are controlled by a proportional-derivative-integral (PID) position controller.
Before each arm motion execution, a trajectory has to be planned in the joint-space. 
The planning is done by MoveIt, which, given a target state in joint or Cartesian space,
calculates the plan to be followed in order to achieve that target. A plan consists of 
a sequence of position, velocity, acceleration points that each joint should implement
to achieve that motion. After a plan is created, MoveIt uses a so called "fake controller" to 
create a file containing the wanted trajectory in joint space, in a .csv format, that will 
be published for execution in Gazebo.
The type of fake controller determines the resulting trajectory. In OceanWATERS, the "interpolate" 
fake controllers is chosen because it interpolates the position points given by the plan, using
a user-defined frequency. The type of fake controller and the desired frequency are 
set in the fake_controllers.yaml file. 


When planning an arm trajectory, MoveIt considers a simplified collision
model to avoid interference with the lander body parts, as well as the masses
and inertia of the rigid links. When executing a trajectory, Gazebo simulates
both the kinematics and dynamics of the arm.

### Robotic Arm

The OceanWATERS lander arm is designed to acquire icy subsurface samples near
the vicinity of the lander. The design of the lander arm consists of a
6-degree-of-freedom (DOF) manipulator with multiple end effector tools related to
subsurface sample acquisition. Currently, a notional sample excavation tool and
sample collection end effector have been implemented in simulation. The trench
excavation tool is modeled as a conventional grinder, which is capable of
creating trenches in solid icy materials at depths greater than 10 cm. The
sample collection end effector, modeled as the Phoenix Mars Lander Robotic Arm
(PML RA) scoop, is responsible for removing unwanted excavated trench material
or loose surface material, collecting samples at a target depth, and
transferring the samples to the Sample Transfer Dock (see Figure 3).


<img src="media/lander_links.jpg"/>

*A: Shoulder link, B: Proximal link, C: Distal link, D: Wrist link, E: Hand link
F: Scoop link, G: Grinder link, a: Sample Transfer Dock*

The figure shows the lander arm in detail. The lander arm is a 6 DOF arm with 7
links and 6 revolute joints. The 7 links are shoulder, proximal, distal, wrist,
hand, scoop and grinder (A: to G: in Figure 3). The 6 joints are shoulder pitch,
shoulder yaw, proximal pitch, distal pitch, hand yaw and scoop yaw. The grinder
link is fixed to the hand in the simulation, although it could be considered to
rotate about its longitudinal axis.

The arm can be programmed to move the end effectors along particular directions and orientations to
excavate and acquire samples. The main arm operations that have been designed
with the initial release of the software are summarized as:

1.  Stow: bring the arm to a stowed configuration that does not consume any power.
2.  Un-stow: bring the arm to a default ready/safe configuration.
3.  Guarded move: motion to detect ground near the lander.
4.  Grind: use excavation tool (grinder) to grind hard ice and create a trench.
5.  Dig circular: dig out excavated or loose material with the scoop performing a circular motion.
6.  Dig linear: dig out excavated or loose material with the scoop performing a linear motion.
7.  Deliver sample: deliver samples to the Sample Transfer Dock.
8.  Discard sample: discard tailing.

The arm motion planning for each of the above operations is done by means of ROS services. Services
can be visualized running

> rosservice list /planning/arm

while the OceanWATERS simulation is running. The motion planning services
currently available are:

| ROS service                       | Description                                   |
|-----------------------------------|-----------------------------------------------|
| /planning/arm/dig\_circular       | Dig with the scoop using a circular motion    |
| /planning/arm/dig\_linear         | Dig with the scoop using a linear motion      |
| /planning/arm/guarded\_move       | Move the scoop or grinder to the surface      |
| /planning/arm/stow                | Move the arm to the stowed configuration      |
| /planning/arm/deliver\_sample     | Discard or deliver to dock collected material |
| /planning/arm/grind               | Use the grinder to excavate a trench          |
| /planning/arm/publish\_trajectory | Use the grinder to excavate a trench          |

Among the services above, the first six create a .csv file containing trajectories that the joints have to follow in order to accomplish the corresponding action. The publish_trajectory service is called whenever that trajectory needs to be executed. For instance, if the user wants to simulate the arm collecting a sample at a specific location through a circular motion, the dig_circular service should be called for the planning, followed by publish_trajectory for the plan execution.

The OceanWATERS [autonomy node](https://github.com/nasa/ow_simulator/wiki/Autonomy) uses different subsets of the available motions to dig and collect samples. 

While MoveIt provides solution to the planning problem, the definition of the problem is done using the ROS Python API. Python scripts are written and stored in the ow_lander>config folder. Every time a service is called, the corresponding script runs and provides MoveIt with the motion planning problem to be solved.

The ROS services have specific parameters to be specified in their message fields. The meaning of these message fields is specified in each of the .srv files, as line comments, in the ow_lander>srv folder.

There are two ways to call the ROS services: 
* from RQT>Service Caller, selecting the desired service from the menu and specifying the message fields value
* from terminal, typing the proper ROS command. For instance, for dig_circular, a feasible command is:
> rosservice call /planning/arm/dig_circular True 0 0 0 0 0 False


### Mast Pan/Tilt Head

A high gain antenna is mounted on a pan/tilt head. The antenna is designed to
cover the full sky. It is possible to point the antenna at a particular
direction in the sky using the pan and tilt position controller. An example to
directly control the antenna pan and tilt is:

> rostopic pub /ant\_tilt\_position\_controller/command std\_msgs/Float64 "data:
> 0.5"
>
> rostopic pub /ant\_pan\_position\_controller/command std\_msgs/Float64 "data:
> 0.5"

### Cameras

The final step in the visual simulation pipeline is a camera simulation. Once
images are rendered from the point of view of lander cameras, they are
post-processed to simulate the characteristics of a digital camera.
Specifically, the lander cameras are modeled after the Mars Science Laboratory
(MSL) Mastcam-34 camera and have the following specifications:

-   34 mm focal length (21° x 15° FOV)

-   f/8 lens

-   ISO 130<sup>1</sup>

The camera simulation is implemented as a Gazebo plugin, which uses a GLSL
shader to generate the final rendered image. The plugin is used to simulate each
of the stereo cameras on the lander. It is also utilized by the camera in
`gzclient`, Gazebo’s GUI. Camera and image acquisition parameters are settable via
a number of ROS topics. Adjusting the settings on the gzclient camera is an easy
way to preview what the lander will see if you make the same adjustments to its
cameras.

<img src="media/IRGCameraSimPlugins_render_pipeline.png" />

*Camera image acquisition pipeline model.*

The various steps involved in producing the final rendered camera image are
illustrated in Figure 3. The circles between the rectangles represent the steps
performed by our camera simulation.

The following ROS topics can be used to customize camera behavior. Camera
specific parameters (`energy_conversion`, `read_noise`, `shot_noise`, and
`adc_bits`) default to emulate MSL Mastcam-34 properties. The default exposure is
tuned to capture a properly exposed image in daylight on Europa. Sensor gain and
gamma default to having no effect.

| ROS topic                                          | Default Value |
|----------------------------------------------------|---------------|
| /gazebo/plugins/camera\_sim/exposure <br> /gazebo/plugins/camera\_sim/gui/exposure                      | 0.02 sec      |
| /gazebo/plugins/camera\_sim/energy\_conversion <br> /gazebo/plugins/camera\_sim/gui/energy\_conversion  | 0.01625       |
| /gazebo/plugins/camera\_sim/read\_noise <br> /gazebo/plugins/camera\_sim/gui/read\_noise                | 0.64          |
| /gazebo/plugins/camera\_sim/shot\_noise <br> /gazebo/plugins/camera\_sim/gui/shot\_noise                | 0.091         |
| /gazebo/plugins/camera\_sim/gain <br> /gazebo/plugins/camera\_sim/gui/gain                              | 1.0           |
| /gazebo/plugins/camera\_sim/gamma <br> /gazebo/plugins/camera\_sim/gui/gamma                            | 1.0           |
| /gazebo/plugins/camera\_sim/adc\_bits <br> /gazebo/plugins/camera\_sim/gui/adc\_bits                    | 12.0          |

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

> rostopic pub -1 /gazebo/plugins/camera\_sim/exposure std\_msgs/Float64 0.04

Remember to insert gui/ into the topic name if you want to affect the gzclient
camera instead of the lander camera.

#### Further reading

For additional usage details, see:

> irg\_open/irg\_gazebo\_plugins/src/IRGCameraSimPlugins/README.md

### Power System

The lander is powered by a set of battery packs to perform all its operations.
Under the current operational requirements, the battery pack is discharged
completely at the end of a mission. Under these circumstances, it is crucial to
understand how the batteries behave under different loading conditions and to
capture that knowledge in the form of models that can be used with monitoring,
diagnosis, and prognosis algorithms. For the simulation, an
electrochemistry-based model of lithium-ion batteries is implemented that
captures the significant electrochemical processes, is computationally
efficient, and is of suitable accuracy for reliable state of charge (SOC)
estimation and prediction of remaining useful life (RUL) until the end of
battery discharge under different operating conditions of the lander. The
algorithm output provides information to the decision-making module based on
which the lander can perform specific actions. These can be based on the time of
operation, state of charge of the battery, temperature, etc. See
[Appendix A](Appendices.md) and \[Daigle2013\] for additional details.

#### Power System Node

Using the battery model described above, the ROS node implementing the power
system takes into account the power used by joint actions, and it publishes two
topics:

| ROS topic                                    | Description                                                           |
|----------------------------------------------|-----------------------------------------------------------------------|
| `/power_system_node/state_of_charge`       | Estimation of the current battery voltage level.                      |
| `/power_system_node/remaining_useful_life` | The current best prediction for time left until the end of discharge. |

Both topics are published at a default rate of 1Hz. The average computing power,
average power consumption from other lander functions such as cameras and
thermal systems, and the battery temperature are estimates which may need to be
adjusted by the user for more specific cases.

**NOTE: In the current release of OceanWATERS, the power system node is not integrated with a battery model -- this is work in progress.  The ROS topics listed in the table above broadcast SOC and RUL values that are read from static power profiles found in `.csv` files in the `ow_simulator/ow_power_system/data` directory.  See the `README.md` file in the parent directory for instructions on power profile selection.**

--------------------------------------------------------------------------------

1. The equivalent ISO for the KAI-2020 sensor used by the MSL Mastcam-34 is
   not readily available, so the value for a similar sensor, the KAI-16070, for
   which the information is available
   ([*https://www.onsemi.com/pub/Collateral/KAI-16070-D.PDF*](https://www.onsemi.com/pub/Collateral/KAI-16070-D.PDF)),
   was used.

--------------------------------------------------------------------------------

\[SDT2016\] [Europa Lander Science Definition Team Report](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/)

\[Daigle2013\] M. Daigle and C. Kulkarni, “Electrochemistry based Battery
Modeling for Prognostics”, Annual Conference of the Prognostics and Health
Management Society (PHM 2013), October 2013, New Orleans, LA.
