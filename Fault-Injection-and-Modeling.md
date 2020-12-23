### Introduction

Autonomy algorithms can be made more robust by developing them against degraded
lander systems. To simulate such degradation, faults can be injected into the
simulation.

### Usage

Faults can be set in `rqt`, on the command line, or from a python script.

#### command line

To see all possible faults, do this:

`rosparam list /faults`

To set a particular fault:

`rosrun dynamic_reconfigure dynparam set /faults ant_pan_encoder_failure True`

Here is more information about
[dynparam](http://wiki.ros.org/dynamic_reconfigure#dynamic_reconfigure.2BAC8-groovy.dynparam_command-line_tool).

Note: you cannot use rosparam to set faults:

`rosparam set /faults/ant_pan_encoder_failure True`

That will set the param on the faults node, but it will not propagate to the
rest of the simulation.

#### rqt

In `rqt`, look at the faults section in the `Dynamic Reconfigure` widget. There you
can see and set all faults available in OceanWATERS.

This is a good interface for becoming familiar with faults settings, but when
running trials of new autonomy algorithms, scripted faults will probably be more
useful.

#### Python script

Include the `dynamic_reconfigure` client API:

`import dynamic_reconfigure.client`

Next, set faults on the faults node from anywhere in your script:

```
client = dynamic_reconfigure.client.Client('/faults')
params = { 'ant\_pan_encoder_failure' : 'True',
'ant_tilt_torque_sensor_failure' : 'True' }
config = client.update_configuration(params)
```

### Faults

All possible fault topics can be seen in rqt by observing dynamic reconfigure tab and clicking on the faults.

The addition of faults adds a new hidden topic and rerouting of topics, in particular /joint_states. /joint_states is now renamed as /_original/joint_states, and this information is routed to the faults node, which adds any faults to the 'new' topic /joint_states. All other nodes that previously subscribed to the /joint_states topic are now receiving the version that the faults node outputs. 

Before:
gazebo -> /joint_states (original) -> joint_state_publisher

Now:
gazebo -> /_original/joint_states (original) -> faults (where faults are injected) -> /joint_states (new) -> joint_state_publisher
       
while the OceanWATERS simulation is running. The arm components that we can inject failure to are:

```
ant_pan_encoder_failure
ant_pan_torque_sensor_failure
ant_tilt_encoder_failure
ant_tilt_torque_sensor_failure
dist_pitch_encoder_failure
dist_pitch_torque_sensor_failure
hand_yaw_encoder_failure
hand_yaw_torque_sensor_failure
prox_pitch_encoder_failure
prox_pitch_torque_sensor_failure
scoop_yaw_encoder_failure
scoop_yaw_torque_sensor_failure
shou_pitch_encoder_failure
shou_pitch_torque_sensor_failure
shou_yaw_encoder_failure
shou_yaw_torque_sensor_failure
```
### Messages

Upon the triggering of faults, we have two additional topics that report on the status of the arm. Currently, we report only arm-hardware errors and system faults-arm execution errors. These are published on two topics, called /system_faults_status and /arm_faults_status. 

1) SystemFaults Message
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

### Further reading

For additional usage details, see https://github.com/nasa/ow_simulator/blob/master/ow_faults/README.md

