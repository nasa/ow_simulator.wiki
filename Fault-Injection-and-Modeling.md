Table of Contents
=================

* [Overview](#overview)
* [Injectable Faults](#injectable-faults)
   * [Arm Faults](#arm-faults)
      * [Locked Joint Fault](#locked-joint-fault)
   * [Antenna Faults](#antenna-faults)
   * [Power Faults](#power-faults)
     * [Injectable Power Faults](#injectable-power-faults)
       * [High Power Draw](#high-power-draw)
       * [Custom Power Faults](#custom-power-faults)
       * [Combining Power Faults](#combining-power-faults)
     * [Battery shutdown](#battery-shutdown)
     * [Remaining Useful Life](#remaining-useful-life)
     * [Detectable Power Faults](#detectable-power-faults)
       * [Low State of Charge](#low-state-of-charge)
       * [Instantaneous Capacity Loss](#instantaneous-capacity-loss)
       * [Thermal Failure](#thermal-failure)
   * [Force Torque Sensor Faults](#force-torque-sensor-faults)
* [Usage](#usage)
   * [rqt](#rqt)
   * [Python script](#python-script)
   * [Command line](#command-line)
* [Fault Flags](#fault-flags)
* [Altering and Remapping Telemetry](#altering-and-remapping-telemetry)
* [Further reading](#further-reading)

# Overview

OceanWATERS has components for _fault injection_ and for _fault
detection_.

The fault injection facility supports the simulation of degraded
lander systems.  A variety of faults are _injectable_ by the user, and
any of these could occur naturaly if lander systems are sufficiently
stressed.

The fault detection facility is representative of such a component on
a real lander.  This module monitors lander telemetry and reports
faults that would be detectable at the hardware level.  Any injectable
fault that occurs during a simulation, whether injected by the user or
as the result of lander operations or lander/environment conditions,
is detected by this module.  More advanced and higher levels of fault
detection would need to be implemented in the onboard autonomy;
OceanWATERS comes with simple illustrative fault detection plans
(written in PLEXIL) that recognize solely the injectable faults.

The basic design and mechanism of fault injection and detection in
OceanWATERS, with an added view of the role of autonomy, is shown in
the following diagram.

![Faults Architecture](./images/ow-faults-architecture.jpg)

# Injectable Faults

Specific kinds of faults in the lander arm, antenna, power system, and
force-torque sensor can be injected dynamically as a simulation
scenario runs, or prior to its start.  Faults may be injected using
the RQT GUI, the command line, or scripts.

The following sections describe the specific faults injectable in each
lander system.

## Arm Faults

There are various types of arm faults that can take place in a real
robotic arm. The list includes free-swinging joints, locked joints,
incorrect measured joint position and incorrect measured joint
velocity. OceanWATERS currently only supports locked joint failure.

### Locked Joint Fault

This fault can be injected on each of the joints individually by
setting any of the following flags:

```
dist_pitch_joint_locked_failure
hand_yaw_joint_locked_failure
prox_pitch_joint_locked_failure
scoop_yaw_joint_locked_failure
shou_pitch_joint_locked_failure
shou_yaw_joint_locked_failure
```

Once injected the specific joint will stop moving immediately, and the
state will immediately propagate to the arm firmware which will stop
the arm from moving in case a motion was taking place.  The arm will
stay in a stand-still position until the locked joint failure is
cleared.

There is an option applicable to all joint lock failure faults that
allows the arm to continue moving even when a joint is locked.
Specificaly, all joints except for the locked joint(s) will continue
moving if the arm is already in motion when the fault(s) are injected.
The flag to set this behavior is:

```
arm_motion_continues_in_fault
```

## Antenna Faults

Similar to the arm faults, OceanWATERS currently only implements a
locked joint type of failure for the antenna. The antenna has two
joints and each of the joints can have the failure injected
individually.

```
ant_pan_joint_locked_failure
ant_tilt_joint_locked_failure
```

Unlike the arm failure, when a locked joint failure is injected on
either of the two joints, this does not result in stopping all motion
of the antenna.  Instead, only the affected joint will stop moving.
Once the specific failure is cleared the antenna will resume the last
issued antenna command.

## Power Faults

OceanWATERS supports the injection of one kind of power fault, a
sudden high power draw.  It provides detection of three kinds of power
(battery) faults: low state-of-charge (SOC), thermal fault, and
instantaneous capacity loss; any of these may result from a high power
draw.

### Injectable Power Faults

#### High Power Draw

A sudden high power draw can be injected by specifying a wattage to be
added to the lander's current power draw, and setting the
`high_power_draw` fault flag to True.  The command for each of these,
respectively, is as follows.  The added power draw can be any value
between 1 and 30 watts.

```bash
rosrun dynamic_reconfigure dynparam set /faults high_power_draw [1.0-30.0]
rosrun dynamic_reconfigure dynparam set /faults activate_high_power_draw True
```

RQT provides a graphical user interface for the same:

![RQT faults interface](./images/rqt-power-faults.png)

The `high_power_draw` selection has a slider bar that can be adjusted between
1.0W and 30W, and the exact wattage desired can also be typed into the box to
its right.  The fault is injected by checking the `activate_high_power_draw`
box.

Using either the command line or RQT, the wattage increment can be
dynamically adjusted while the fault is active.

_**Note:** At present, the prognostics engine GSAP has an upper limit
on wattage it can handle, and so its power input has been capped at 30
watts.  If the total power draw is greater than 30 watts, a warning to
this effect will be printed in the simulator's terminal._

High power draw, whether or not it occurs through fault injection,
depletes the battery's charge and causes its temperature to rise, both
at an accelerated rate. Unless the power draw is removed (e.g. fault
cleared) in time, either the low SOC threshold or high
temperature threshold (both predefined) will be reached, the battery
will shut down, and the OceanWATERS simulation will effectively be
over.

#### Custom Power Faults

A customized power fault can be modeled using a _fault profile_ that
characterizes the fault.  A fault profile is an ordered list of timestamps
(seconds from the point of injection), each of which can prescribe an increment to
the lander's power draw (wattage)<sup>1</sup>.

Fault profiles are specified in comma-separated-values (CSV) files, and must be
filed in `ow_simulator/ow_power_system/profiles`.  A custom
fault is injected by specifying its profile's filename and then activating the
custom fault flag.  The commands for these, respectively, are the following.

```
rosrun dynamic_reconfigure dynparam set /faults custom_fault_name [file_name]
rosrun dynamic_reconfigure dynparam set /faults activate_custom_fault True
```

RQT provides a graphical user interface for the same -- see the image in the
previous section.  Type the desired profile's filename into
`custom_fault_profile`<sup>2</sup> and then check `activate_custom_fault` to inject the
fault.

When a fault profile is exhausted, i.e. simulation time passes its last time
index, the custom fault will be deactivated.  It may be reactivated, and the
profile will start from the beginning.

If a custom fault is deactivated before it is exhausted, i.e. by setting its
fault flag to false, and then reactivated later, the profile will start from the
beginning.


#### Combining Power Faults

High power draw and custom faults can be combined, in any order, and each can be
deactivated and reactivated as desired.  The total wattage increment at each
timepoint will be that of the high power draw added to that of the custom fault
for that timepoint.


### Battery Shutdown

Battery shutdown is indicated by all of the three battery telemetries
having a value of 0.0:

```
/power_system_node/state_of_charge
/power_system_node/remaining_useful_life
/power_system_node/battery_temperature
```

Specifically, when the either the state of charge or battery
temperature read 0.0, all three telemetries will become 0.0,
indicating battery failure.  Due to the stochasticity in the GSAP
prognostics module, _either_ the high temperature or low voltage
threshold may be crossed first.

### Remaining Useful Life

The estimated remaining useful life (RUL) of the battery, published on
the topic `/power_system_node/remaining_useful_life`, should degrade
linearly, at a rate that depends on the lander's power draw.  The
following plot, produced by a standalone simulation using the
prognostics engine, shows estimation of the inverse property, End of
Discharge (EOD), during a constant power draw of approximately 25
watts.

![](./media/EOD.jpg)

_**Note**: At the time of this writing, there is a known bug with the
RUL reading when a sufficiently high power draw is injected.  It may
drop to 0.0 quickly, or display erratic patterns.  This issue is being
investigated as of 7/18/22._

### Detectable Power Faults

OceanWATERS models three kinds of battery failure that can all result
from a high power draw.

#### Low State of Charge

A _low state of charge power failure_ is an indicator that the state
of charge (SOC) of the battery, which is the percentage of its charge
remaining, has fallen below a predefined threshold.  This threshold is
based on the lander's operational requirements and is currently set at
0.10 (10%).

The following plot illustrates the typical effect of a sustained ~25
watt power draw on the `/power_system_node/state_of_charge` telemetry.

![](./media/Low_SOC_Fault.jpg)

#### Instantaneous Capacity Loss

An _instantaneous capacity loss power failure_ is related to state of
charge (SOC) and results when two consecutive SOC readings exceed a
predefined delta, currently set at 0.05 (5%).

This fault typically represents a sudden high power drawn from the
battery by an unknown parasitic load, which leads to a rapid drop in
the battery capacity.

Though not yet modeled in OceanWATERS, a similar situation could
result in a multi-cell battery if one of the parallel banks of the
battery pack were disconnected due to a connection failure.

This fault's effect on the `/power_system_node/state_of_charge`
telemetry is examplified by the following plot.  It is the sudden
power drop that differentiates this fault from the low SOC fault.

![](./media/Instantaneous_Capacity_Loss_Fault.jpg)

#### Thermal Failure

A thermal fault indicates a rise in the battery temperature above a
preset safety temperature threshold, which is 70 degrees Celsius in
the presently modeled single-cell battery.  This threshold is such
that _recovery_ is possible if the fault is cleared before the
temperature is reached; the battery should gradually cool and continue
performing normal operation.

Not presently modeled is _thermal runaway_, i.e. the battery
temperature going so high that recovery is not possible.  In the
present model, the battery will shut down if and when the
aforementioned safety temperature threshold is reached.

This fault's effect on the `/power_system_node/battery_temperature`
telemetry under a ~25 watt load is characterized by the following
plot.  Note that in practice, the battery may shut down before the
safety limit is reached, because of the temperature's effect on state
of charge.

![](./media/Thermal_Fault.jpg)

## Force Torque Sensor Faults

The simulation currently models three types of faults that affect the
behavior of the force torque (f/t) sensor:

  - zero signal
  - signal bias
  - increase signal noise

You can inject any combination of the three faults using the provided
RQT faults interface (see more about RQT in the Usage section below):

![](./media/ft_sensor_faults_ui.png)

The **enable** checkbox needs to be checked for any of the f/t sensor
faults to take effect.


The following table lists each individual fault along with the
observed f/t sensor response:

| Fault | Signal |
| :----------- | :----------- |
| Zero Signal | ![](./media/ft_sensor_zero_signal.png) |
| Signal Bias | ![](./media/ft_sensor_signal_bias.png) |
| Increased Signal Noise | ![](./media/ft_sensor_increased_signal_noise.png) |


# Usage

Faults can be set in `rqt`, on the command line, or from a python script.

## rqt

In the `rqt` application, look at the `faults` section in the `Dynamic
Reconfigure` tab. There you can see and inject all faults available
in OceanWATERS, by checking the boxes next to the desired faults.

![RQT faults interface](./images/rqt-faults.png)

The `rqt` interface is helpful for becoming familiar with faults settings, and
for interactive simulation.  The following sections describe how to inject
faults using scripts and on the command line.

## Python script

Include the `dynamic_reconfigure` client API:

`import dynamic_reconfigure.client`

Next, set faults on the faults node from anywhere in your script:

```
client = dynamic_reconfigure.client.Client('/faults')
params = { 'ant\_pan_encoder_failure' : 'True',
'ant_tilt_torque_sensor_failure' : 'True' }
config = client.update_configuration(params)
```

## Command line

List all available faults with the following command:

`rosparam list /faults`

To inject a particular fault:

`rosrun dynamic_reconfigure dynparam set /faults ant_pan_encoder_failure True`

Here is more information about
[dynparam](http://wiki.ros.org/dynamic_reconfigure#dynamic_reconfigure.2BAC8-groovy.dynparam_command-line_tool).

NOTE: you cannot use `rosparam` to set faults:

`rosparam set /faults/ant_pan_encoder_failure True`

This will set the parameter on the faults node, but it will not
propagate to the rest of the simulation.

# Fault Flags

There are four ROS topics, with associated message types, that provide
a comprehensive summary of faults status in the lander.  These topics
are also called _fault flags_ and are bit fields that encode various
fault conditions.  The fault flags and their message definitions is as
follows.

1) `SystemFaults` message, published on the `/system_faults_status` topic.

```
Header header
uint64 value
uint64 NONE = 0
uint64 SYSTEM = 1
uint64 ARM_GOAL_ERROR = 2
uint64 ARM_EXECUTION_ERROR = 4
uint64 TASK_GOAL_ERROR = 8
uint64 CAM_GOAL_ERROR = 16
uint64 CAM_EXECUTION_ERROR = 32
uint64 PT_GOAL_ERROR = 64
uint64 PT_EXECUTION_ERROR = 128
uint64 LANDER_EXECUTION_ERROR = 256
```

2) `ArmFaults` message, published on the `/arm_faults_status` topic.

```
Header header
int32 value
int32 None = 0
int32 Hardware = 1
int32 TrajectoryGeneration = 2
int32 Collision = 3
int32 EStop = 4
int32 PositionLimit = 5
int32 TorqueLimit = 6
int32 VelocityLimit = 7
int32 NoForceData = 8
```

3) `PtFaults` (pan/tilt faults) message, published on the
`/pt_faults_status` topic.

```
Header header
int32 value
int32 None = 0
int32 Hardware = 1
int32 JointLimit = 2
```

4) `PowerFaults` message, published on the `/power_faults_status` topic.

```
Header header
int32 value
int32 None = 0
int32 Hardware = 1
```

# Altering and remapping telemetry

In essence, fault injection alters lander telemetry, giving it a "faulty" value.
In some cases, telemetry is _remapped_ such that the original telemetry is
preserved on a "hidden" topic (used by the simulator).  For example, when an arm
fault is injected, `/joint_states` is renamed to `/_original/joint_states`. This
'original' topic is routed first to the faults node, which injects any faults to
the 'new' topic `/joint_states`. All other nodes that previously subscribed to
the `/joint_states` topic are now receiving the version that the faults node
outputs.  This is further illustrated as follows.

Prior to fault injection:
`Gazebo -> /joint_states (original) -> joint_state_publisher`

With injected fault:

```
Gazebo -> /_original/joint_states (original)
       -> faults (where faults are injected)
       -> /joint_states (new)
       -> joint_state_publisher
```

# Further reading

For additional usage details, see
https://github.com/nasa/ow_simulator/blob/master/ow_faults/README.md

---------------------------------------------------------------------------------

1. The example fault profiles included in Release 10 also specify voltage and
battery temperature incements, but these are unused.

2. A file selection dialog would be convenient and less-error prone than
type-in, but no mechanism by which to do this in `rqt` was easily found at the
time of development.

