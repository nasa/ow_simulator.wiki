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

`rosrun dynamic\_reconfigure dynparam set /faults ant\_pan\_encoder\_failure True`

Here is more information about
[dynparam](http://wiki.ros.org/dynamic_reconfigure#dynamic_reconfigure.2BAC8-groovy.dynparam_command-line_tool).

Note: you cannot use rosparam to set faults:

`rosparam set /faults/ant\_pan\_encoder\_failure True`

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

`import dynamic\_reconfigure.client`

Next, set faults on the faults node from anywhere in your script:

```
client = dynamic\_reconfigure.client.Client('/faults')
params = { 'ant\_pan\_encoder\_failure' : 'True',
'ant\_tilt\_torque\_sensor\_failure' : 'True' }
config = client.update\_configuration(params)
```

### Faults

All possible fault topics can be seen by running:

`rosparam list /faults`

while the OceanWATERS simulation is running. The fault topics currently
available are:

```
/faults/ant\_pan\_encoder\_failure
/faults/ant\_pan\_torque\_sensor\_failure
/faults/ant\_tilt\_encoder\_failure
/faults/ant\_tilt\_torque\_sensor\_failure
/faults/dist\_pitch\_encoder\_failure
/faults/dist\_pitch\_torque\_sensor\_failure
/faults/hand\_yaw\_encoder\_failure
/faults/hand\_yaw\_torque\_sensor\_failure
/faults/prox\_pitch\_encoder\_failure
/faults/prox\_pitch\_torque\_sensor\_failure
/faults/scoop\_yaw\_encoder\_failure
/faults/scoop\_yaw\_torque\_sensor\_failure
/faults/shou\_pitch\_encoder\_failure
/faults/shou\_pitch\_torque\_sensor\_failure
/faults/shou\_yaw\_encoder\_failure
/faults/shou\_yaw\_torque\_sensor\_failure
```

### Further reading

For additional usage details, see https://github.com/nasa/ow_simulator/blob/master/ow_faults/README.md

