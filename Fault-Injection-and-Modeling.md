Table of Contents
=================

* [Overview](#overview)
* [Fault Injection](#fault-injection)
   * [Arm Faults](#arm-faults)
      * [Locked Joint Fault](#locked-joint-fault)
   * [Antenna Faults](#antenna-faults)
   * [Power Faults](#power-faults)
   * [Force Torque Sensor Faults](#force-torque-sensor-faults)
* [Usage](#usage)
   * [rqt](#rqt)
   * [Python script](#python-script)
   * [command line](#command-line)
* [Fault Detection](#fault-detection)
* [Altering and Remapping Telemetry](#altering-and-remapping-telemetry)
* [Faults Architecture](#faults-architecture)
* [Further reading](#further-reading)

# Overview

OceanWATERS has a fault injection facility to support the simulation of degraded lander systems.  Any _injectable_ fault that occurs during a simulation, whether injected by the user or the result of lander operations or lander/environment conditions, is detected by the lander in a fashion that represents realistic onboard fault detection.  More advanced and higher levels of fault detection would need to be implemented in the onboard autonomy; OceanWATERS comes with simple illustrative fault detection plans (written in PLEXIL) that recognize solely the injectable faults.

# Fault Injection

Specific types of faults in the lander arm, antenna, power system, and force-torque sensor can be injected dynamically as a simulation scenario runs, or prior to its start.  Faults may be injected using the RQT GUI, the command line, or scripts.

The following sections describe the specific faults injectable in each lander system.  
       
## Arm Faults 
There are various types of arm faults that can take place in a real robotic arm. The list includes free-swinging joints, locked joints, incorrect measured joint position and incorrect measured joint velocity. OceanWATERS currently only supports locked joint failure.

### Locked Joint Fault
This fault can injected on each of the joints individually by setting any of the following flags:
```
dist_pitch_joint_locked_failure
hand_yaw_joint_locked_failure
prox_pitch_joint_locked_failure
scoop_yaw_joint_locked_failure
shou_pitch_joint_locked_failure
shou_yaw_joint_locked_failure
```
Once injected the specific joint will stop moving immediately, and the state will immediately propagate to the arm firmware which will stop the arm from moving in case a motion was taking place.  The arm will stay in a stand-still position until the locked joint failure is cleared.

## Antenna Faults
Similar to the arm faults, OceanWATERS currently only implements a locked joint type of failure for the antenna. The antenna has two joints and each of the joints can have the failure injected individually.
```
ant_pan_joint_locked_failure
ant_tilt_joint_locked_failure
```
Unlike the arm failure, when a locked joint failure is injected on either of the two joints, this does not result in stopping all motion of the antenna.  Instead, only the affected joint will stop moving.  Once the specific failure is cleared the antenna will resume the last issued antenna command.

## Power Faults 

The following Power faults are injectable to observe their effects on the battery operation. The injected faults can be classified as gradual faults and instantaneous faults. Gradual faults change over several timesteps once they are injected, this predominantly is due to the operational constraints of the battery. Currently, all the power faults are injected individually and not as a combination of faults.  

```
low_state_of_charge_power_failure
instantaneous_capacity_loss_power_failure
thermal_power_failure
```
low_state_of_charge_power_failure: This fault is an indicator of low state-of-charge (SOC) in the battery. The SOC thresholds are based on operational requirements. The default SOC threshold value is set to 10%. This fault indicates that the battery is low in its capacity so that a decision can be made (by onboard autonomy) based on SOC level and any planned lander operations. The telemetry information transmitted is the SOC percentage value.  

instantaneous_capacity_loss_power_failure: Operational limits of current drawn from the battery are known prior based on design documentation. This fault indicates a sudden high power drawn from the batteries by an unknown parasitic load.  

At the cell level, this fault is instantiated due to a sudden parasitic load i.e. increased resistance which draws a high current which leads to a gradual drop in the battery capacity. The telemetry information transmitted is voltage and SOC percentage value. 
 
A similar scenario may be observed at the battery intra-pack level, if one of the parallel banks of the battery pack is disconnected due to connection failures, an instantaneous capacity loss is observed. The scenario at pack-level is currently not being implemented in the release and will be updated for an upcoming release. 

thermal_power_failure: Thermal fault indicates a rise in the battery temperature above a preset safety temperature threshold. This is to avoid the battery operating in high temperatures which decrease the operational efficiency or may lead to thermal runaway conditions. The telemetry information transmitted is temperature and SOC percentage value. 

**Behavior**
On any instance or combination of power faults, the system's expected behavior is stop all but critical tasks. This behavior is in progress and currently, power faults have no impact on the behavior of the system. 

## Force Torque Sensor Faults
The simulation currently models three types of faults that affect the behavior of the force torque sensor:
  - zero signal
  - signal bias
  - increase signal noise

You can inject any combination of the three faults using the provided RQT faults interface:  
![](./media/ft_sensor_faults_ui.png)  
The **enable** checkbox needs to be checked first for any of the f/t sensor faults to take effect.    


The following lists each individual fault along with the observed f/t sensor response: 
| Fault | Signal |
| :----------- | :----------- |
| Zero Signal | ![](./media/ft_sensor_zero_signal.png) |
| Signal Bias | ![](./media/ft_sensor_signal_bias.png) |
| Increased Signal Noise | ![](./media/ft_sensor_increased_signal_noise.png) |  


# Usage

Faults can be set in `rqt`, on the command line, or from a python script.

## rqt

In `rqt`, look at the faults section in the `Dynamic Reconfigure` widget. There you
can see and set all faults available in OceanWATERS. There, you can select any faults and check the box to inject that particular fault. 

This is a good interface for becoming familiar with faults settings, but when
running trials of new autonomy algorithms, scripted faults will probably be more
useful.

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

## command line

To see all possible faults, do this:

`rosparam list /faults`

To set a particular fault:

`rosrun dynamic_reconfigure dynparam set /faults ant_pan_encoder_failure True`

Here is more information about
[dynparam](http://wiki.ros.org/dynamic_reconfigure#dynamic_reconfigure.2BAC8-groovy.dynparam_command-line_tool).

Note: you cannot use `rosparam` to set faults:

`rosparam set /faults/ant_pan_encoder_failure True`

That will set the param on the faults node, but it will not propagate to the
rest of the simulation.

# Fault Detection

Upon the triggering of faults, we have two additional topics that report on the status of the arm. We currently report general high-level system faults-arm execution errors and specific component errors: arm-hardware errors, power-hardware errors, and antenna hardware errors. These are published on the respective topics, called `/system_faults_status`, `/arm_faults_status`, `/power_faults_status`, and `/pt_faults_status`.  These topics are also called _fault flags_.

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

In essence, fault injection alters lander telemetry, giving it a _faulty_ value.  In some cases, telemetry is _remapped_ such that the original telemetry is preserved on a "hidden" topic (used by the simulator).  

For example, when an arm fault is injected, `/joint_states` is renamed to `/_original/joint_states`. This 'original' topic is routed first to the faults node, which injects any faults to the 'new' topic `/joint_states`. All other nodes that previously subscribed to the `/joint_states` topic are now receiving the version that the faults node outputs.  This is further illustrated as follows.

Prior to fault injection:
`Gazebo -> /joint_states (original) -> joint_state_publisher`

With injected fault:
`Gazebo -> /_original/joint_states (original) -> faults (where faults are injected) -> /joint_states (new) -> joint_state_publisher`

# Faults Architecture

The basic design and mechanism of fault injection and handling in OceanWATERS, with an added view of the role of autonomy, is shown in the following diagram.

[[/images/ow-faults-architecture.jpg|Faults Architecture]]

# Further reading

For additional usage details, see https://github.com/nasa/ow_simulator/blob/master/ow_faults/README.md

