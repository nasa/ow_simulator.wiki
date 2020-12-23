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


while the OceanWATERS simulation is running. The fault topics currently
available are:

```
/faults/ant_pan_encoder_failure
/faults/ant_pan_torque_sensor_failure
/faults/ant_tilt_encoder_failure
/faults/ant_tilt_torque_sensor_failure
/faults/dist_pitch_encoder_failure
/faults/dist_pitch_torque_sensor_failure
/faults/hand_yaw_encoder_failure
/faults/hand_yaw_torque_sensor_failure
/faults/prox_pitch_encoder_failure
/faults/prox_pitch_torque_sensor_failure
/faults/scoop_yaw_encoder_failure
/faults/scoop_yaw_torque_sensor_failure
/faults/shou_pitch_encoder_failure
/faults/shou_pitch_torque_sensor_failure
/faults/shou_yaw_encoder_failure
/faults/shou_yaw_torque_sensor_failure
```

### Further reading

For additional usage details, see https://github.com/nasa/ow_simulator/blob/master/ow_faults/README.md

