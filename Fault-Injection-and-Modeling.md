Table of Contents
=================

* [Overview](#overview)
* [Fault Injection](#fault-injection)
   * [Arm Faults](#arm-faults)
      * [Locked Joint Fault](#locked-joint-fault)
   * [Antenna Faults](#antenna-faults)
   * [Power Faults](#power-faults)
      * [Limitations](#limitations)
      * [Fault injection mechanism](#fault-injection-mechanisms)
      * [Battery shutdown](#battery-shutdown)
      * [Behaviors common to all power faults](#behaviors-common-to-all-power-faults)
      * [low_state_of_charge_power_failure](#low_state_of_charge_power_failure)
      * [instantaneous_capacity_loss_power_failure](#instantaneous_capacity_loss_power_failure)
      * [thermal_power_failure](#thermal_power_failure)
   * [Force Torque Sensor Faults](#force-torque-sensor-faults)
* [Usage](#usage)
   * [rqt](#rqt)
   * [Python script](#python-script)
   * [Command line](#command-line)
* [Fault Detection](#fault-detection)
* [Altering and Remapping Telemetry](#altering-and-remapping-telemetry)
* [Faults Architecture](#faults-architecture)
* [Further reading](#further-reading)

# Overview

OceanWATERS has a fault injection facility to support the simulation
of degraded lander systems.  Any _injectable_ fault that occurs during
a simulation, whether injected by the user or the result of lander
operations or lander/environment conditions, is detected by the lander
in a fashion that represents realistic onboard fault detection.  More
advanced and higher levels of fault detection would need to be
implemented in the onboard autonomy; OceanWATERS comes with simple
illustrative fault detection plans (written in PLEXIL) that recognize
solely the injectable faults.

# Fault Injection

Specific types of faults in the lander arm, antenna, power system, and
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
This fault can injected on each of the joints individually by setting
any of the following flags:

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

The following power system fault flags can be
set to observe their effects on battery operation.

```
low_state_of_charge_power_failure
instantaneous_capacity_loss_power_failure
thermal_power_failure
```

Each of these faults is described in detail in sections below.

### Limitations

Release 9 of OceanWATERS has several restrictions and limitations in
power fault modeling, _none of which are enforced by the simulator or
its user interface_.

1. Only _one_ power fault may be injected per simulator run
(roslaunch); combinations or sequences of faults are not
supported. Unspecified behavior will result if more than one power
fault is injected, either concurrently or in sequence.

2. OceanWATERS has not yet developed a model for the _clearing_ of
power faults.  If a power fault is injected, and then cleared (its box
unchecked or associated ROS parameter set to false), behavior is
unspecified.  In practice, battery life is extended if a fault is
cleared at some point before its low voltage or high temperature
thresholds are reached, but at present there is no model for the
expected behavior.

### Fault injection mechanism

Fault injection works by artificially incrementing the battery's
current power draw (in watts) by values that characterize the given
fault and lead to corresponding changes to voltage and temperature.
The increments used are taken from the respective fault profiles
(`.csv` files) in `ow_simulator/ow_power_system/data`.

In principle the user could edit these profiles to simulate different
fault patterns, but note that the current profiles were validated in a
standalone environment (using Matlab) against GSAP's battery and
prognostic model.

### Battery shutdown

Any of the injected faults will eventually lead to the battery
shutting down (and the simulation effectively being complete).
Battery shutdown is indicated by any or all of the three battery
telemetries having a value of 0.0:

```
/power_system_node/state_of_charge
/power_system_node/remaining_useful_life
/power_system_node/battery_temperature
```

Note that once the battery reaches a lower set voltage threshold value the model stops and this leads to all the telemetry values going to zero. 

### Behaviors common to all power faults

In all three of the available power faults, the battery's temperature
will rise, and state of charge (voltage) will drop, at an accelerated
rate.  Due to the stochasticity in the prognostics module, _either_
the high temperature or low voltage threshold may be crossed first.
Either occurrence triggers battery shutdown, described in the previous
section.

Also, in all three of these faults, the estimated remaining useful
life (RUL) of the battery, published on the topic
/power_system_node/remaining_useful_life, should degrade linearly.
The following plot, produced by a standalone simulation using the
prognostics engine (GSAP), shows estimation of the inverse property,
End of Discharge (EOD).

[[/media/EOD.jpg]]

_NOTE: At the time of this writing, there is a known problem with RUL
values in Release 9, in particular when power faults are injected.
The RUL may have erratic patterns, such as becoming 0 for periods, or
drop to 0 soon after the fault is injected.  These problems are being
investigated as of 4/13/22._


### low_state_of_charge_power_failure

This fault is an indicator of low state-of-charge (SOC) in the
battery. The low SOC threshold is based on the lander's operational
requirements and is currently set at 10%.  Injecting this fault
accelerates the battery's discharge rate so that the low SOC threshold
is reached much sooner than normal.  The accelerated discharge occurs
in two phases.  For the first minute after the fault is injected, a
relatively small incremental power value is drawn from the battery,
and then a high power draw is induced.  (This one-minute delay in the
actual fault injection simulates normal operation of the battery prior
to the fault, and is for demonstration purposes.  The delay can be
changed or removed by editing `low_state_of_charge_power_failure.csv`).

This fault's effect on the `/power_system_node/state_of_charge`
telemetry is characterized by the following diagram.

[[/media/Low_SOC_Fault.jpg]]

### instantaneous_capacity_loss_power_failure

This fault simulates a sudden high power drawn from the batteries by
an unknown parasitic load, which leads to a rapid drop in the battery
capacity.  This drop is modeled in two phases.  For the first two
minutes after the fault is injected, a relatively small incremental
power value is drawn from the battery, and then a high power draw is
induced.  (This two-minute delay in the actual fault injection
simulates normal operation of the battery prior to the fault, and is
for demonstration purposes.  The delay can be changed or removed by
editing `instantaneous_capacity_loss_power_failure.csv`).

Though not yet modeled in OceanWATERS, a similar situation could
result in a multi-cell battery if one of the parallel banks of the
battery pack were disconnected due to a connection failure.

This fault's effect on the `/power_system_node/state_of_charge`
telemetry is characterized by the following diagram.

[[/media/Instantaneous_Capacity_Loss_Fault.jpg]]

### thermal_power_failure

A thermal fault indicates a rise in the battery temperature above a
preset safety temperature threshold, which is 50 degrees Celsius in
the presently modeled single-cell battery.  This threshold is such
that _recovery_ is possible if the fault is cleared before the
temperature is reached; the battery should gradually cool and continue
performing.  This fault works by injecting a uniform high power load
on the battery.

Not presently modeled is _thermal runaway_, i.e. the battery
temperature going so high that recovery is not possible.  In the
present model, the battery will shut down if and when the
aforementioned safety temperature threshold is reached.

This fault's effect on the `/power_system_node/battery_temperature`
telemetry is characterized by the following diagram.  Note that in
practice, the battery may shut down before the safety limit is
reached, because of the temperature's effect on state of charge.

[[/media/Thermal_Fault.jpg]]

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
Reconfigure` widget. There you can see and inject all faults available
in OceanWATERS, by checking the boxes next to the desired faults.

[[/images/rqt-faults.png|rqt faults interface]]

This interface is helpful for becoming familiar with faults settings,
and for interactive simulation.  When running trials of new autonomy
algorithms, scripted faults will probably be more useful.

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

Note: you cannot use `rosparam` to set faults:

`rosparam set /faults/ant_pan_encoder_failure True`

This will set the parameter on the faults node, but it will not
propagate to the rest of the simulation.

# Fault Detection

Upon the triggering of faults, we have two additional topics that
report on the status of the arm. We currently report general
high-level system faults-arm execution errors and specific component
errors: arm-hardware errors, power-hardware errors, and antenna
hardware errors. These are published on the respective topics, called
`/system_faults_status`, `/arm_faults_status`, `/power_faults_status`,
and `/pt_faults_status`.  These topics are also called _fault flags_.

1) `SystemFaults` Message
System Faults messages are bitmasks having the values below.

```
#System fault status mask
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

2) ArmFaults Message
```
#Arm fault status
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

3) Antenna Pant Tilt Message
```
#Pan/Tilt fault status
Header header
int32 value
int32 None = 0
int32 Hardware = 1
int32 JointLimit = 2
```

4) Power Message
```
#Power fault status
Header header
int32 value
int32 None = 0
int32 Hardware = 1
```

# Altering and remapping telemetry

In essence, fault injection alters lander telemetry, giving it a
_faulty_ value.  In some cases, telemetry is _remapped_ such that the
original telemetry is preserved on a "hidden" topic (used by the
simulator).

For example, when an arm fault is injected, `/joint_states` is renamed
to `/_original/joint_states`. This 'original' topic is routed first to
the faults node, which injects any faults to the 'new' topic
`/joint_states`. All other nodes that previously subscribed to the
`/joint_states` topic are now receiving the version that the faults
node outputs.  This is further illustrated as follows.

Prior to fault injection:
`Gazebo -> /joint_states (original) -> joint_state_publisher`

With injected fault:

```
Gazebo -> /_original/joint_states (original)
       -> faults (where faults are injected)
       -> /joint_states (new)
       -> joint_state_publisher
```

# Faults Architecture

The basic design and mechanism of fault injection and handling in
OceanWATERS, with an added view of the role of autonomy, is shown in
the following diagram.

[[/images/ow-faults-architecture.jpg|Faults Architecture]]



# Allow arm to move on Arm faults. 

The default behavior of the arm is to stop moving when a arm-fault is detected. Some users might want to observe the behavior of the arm when a certain fault is injected. To facilitate this a new feature has been added which allows the arm to continue to move even when a fault is injected. Under Dynamic Reconfigure tab in the faults section there is a option to enable or disable this behavior. 

## Test
```bash
roslaunch ow atacama_y1a.launch
```
In a separate terminal check rosparam get /faults/continue_arm_in_fault - it should be set to false. You can change it to true using  rqt check the following box.
```bash
rqt > Dynamic Reconfigure > faults > continue_arm_in_fault
```
Use ros action to command any motion example 
```bash
./unstow_action_client.py
```
Insert a fault using rqt
```bash
rqt > Dynamic Reconfigure > faults > shou_yaw_joint_locked_failure
```
Observe the difference in behavior with stopping the arm in fault or allowing the motion.


## Observed Behavior

With "arm_motion_continues_in_fault" is false (default):

When arm fault(s) are injected while arm is in motion, the arm is stopped immediately, using the ArmStop ROS action.
When all arm faults are cleared:
Arm will continue and complete motion IFF action had not timed out, otherwise arm will remain where it was stopped, though there may be a slight movement when faults are cleared.
Action server will end in Failed state, and client will receive ‘aborted’ result, even if arm motion completes.
 

With "arm_motion_continues_in_fault" is true:

When arm fault(s) are injected while arm is in motion, the arm is NOT stopped; it will continue its planned motion.
The arm’s motion will be affected by the injected faults.  For example one or more joints may not move.
The action server and client will end failed/aborted.
If arm faults are cleared before the arm motion has finished, the action will end successfully.  (This needs much more testing).
 

Regardless of "arm_motion_continues_in_fault" setting:

When arm fault(s) are injected with arm at rest, arm actions will not start.  Furthermore:
If the arm faults are not cleared, the action server and client end in a failed/aborted state.
If the arm faults are cleared “soon enough” after initiating an action, the arm will NOT start moving, however the action server and client will end in a success state.  

# Further reading

For additional usage details, see
https://github.com/nasa/ow_simulator/blob/master/ow_faults/README.md