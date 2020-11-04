Launching and Running the Simulation
------------------------------------
If you have not already done so, you will need to set up your development
environment, download OceanWATERS, and build it. To do this, see the [Getting
Started](https://github.com/nasa/ow_simulator#getting-started) section in our
main code repository.

To run OceanWATERS, execute the following commands:
```
cd oceanwaters_ws
source devel/setup.bash
roslaunch ow atacama_y1a.launch
```
(Subsequent launches in the same console will only require the last line.)

This will result in the production of a fair amount of console output as well as
display of `rqt`, `rviz`, and `Gazebo` windows that are useful for debugging
and system understanding. `rqt` provides a customizable GUI for inspecting
inter-process messaging and viewing simulated camera images. [rviz](http://wiki.ros.org/rviz)
provides interactive 3D visualization showing planned lander arm trajectories
and executed arm trajectories, and the Gazebo GUI provides interactive 3D
visualization of the lander operating within the planetary surface environment.

### Console Output

The sheer amount of console output can be unsettling to new ROS users, but it is
to be expected. You may also see some error messages that can be safely ignored.
Unfortunately, ROS typically launches all its nodes simultaneously. This can
cause them to emit warnings and errors before nodes are all properly
communicating with one another. Some errors you may see:
```
[ERROR] [1600978208.628103326]: Failed to find 3D sensor plugin parameters for octomap generation
[ERROR] [1562963343.559613217]: Could not find the planner configuration 'None' on the param server
[ERROR] [1562963345.732187182]: Got low value for ros::Time::now() in the solar frame publisher: 0.000000000
[Err] [msgs.cc:2883] Unrecognized geometry type
[Err] [CameraSimVisualPlugin.cpp:46] Camera is null. CameraSimVisualPlugin won't load.
Error [Element.cc:702] Missing element description for [param]
[Err] [Scene.cc:2949] Light [lander::lander_lights_link::lander_light_light1] already exists. Use topic ~/light/modify to modify it.
[ERROR] [1562963346.929316708, 1631761200.000999928]: CelestialBodyPlugin::OnUpdate - "site" passed to lookupTransform argument target_frame does not exist.
[ERROR] [1600978213.758398746, 1916524801.982500076]: CelestialBodyPlugin::OnUpdate - "sun" passed to lookupTransform argument source_frame does not exist.
[ERROR] [1600978213.763400607, 1916524801.987499952]: CelestialBodyPlugin::OnUpdate - "jupiter" passed to lookupTransform argument source_frame does not exist.   
ERROR 1: TIFFFieldWithTag:Internal error, unknown tag 0x829a
ERROR 1: TIFFFieldWithTag:Internal error, unknown tag 0x829a
```

### Tutorials

Please see our [Tutorials](Tutorials) page for some practical examples of
running OceanWATERS and an introduction to the simulator's capabilities.

### System Introspection

When launching OceanWATERS in its default configuration, some windows will
appear on your screen. Among these are `gzclient` (Gazebo's user interface),
`rviz`, and `rqt`. These are the most feature-rich tools for introspection,
debugging, and human interaction in a ROS/Gazebo simulation, and they should be
your first stop for understanding what is happening in OceanWATERS.

ROS inter-process communication is in the form of messages published and
subscribed to on named channels, or [topics](http://wiki.ros.org/Topics), in ROS terminology. In
addition to topics, ROS implements concepts of [services and actions](https://wiki.ros.org/ROS/Patterns/Communication#Communication_via_Topics_vs_Services_vs_X).
A processes communicating via ROS topics, services, or actions is referred to as
a `node`.

ROS provides a number of tools for monitoring message
traffic as well as understanding system configuration and node connectivity. The
following command:
```
rosnode list
```

will list all running nodes. To learn a particular node's details, such as
information about its subscriptions and services, use:
```
rosnode info <node name>
```

The rostopic command-line tool provides a means of
interacting with the ROS topics of a running network of ROS nodes. For example:
```
rostopic list
```
will list the current active topics, and:
```
rostopic echo /topic_name
```
will display messages published to the `/topic_name` topic. The rostopic tool
also provides the capability to manually publish a message on a topic.

Similar to rostopic, the rosservice command line tool provides information on
active services. For example:
```
rosservice list
```
will list current active services.

The `rqt` tool can display a graph of ROS
nodes with topics, this facility is also available in the standalone `rqt_graph`
tool.

### Event Logging

Event logging in OceanWATERS utilizes ROS's existing logging capabilities.
During runtime the ROS topic `rosout_agg` provides an aggregated feed of all
events logged by OceanWATERS nodes, and this feed can provide moment-to-moment
updates on events as they occur in the simulation.

The GUI `rqt_console` can be used during runtime to view logged events as they
are published, and events can be filtered by [verbosity level](http://wiki.ros.org/Verbosity%20Levels).

Each simulation run will generate a rosout.log that contains, in text format,
the aggregated feed in its entirety. The rosout.log for the most recently ran
simulation can be found inside the \~/.ros/log/latest directory, or if you've
set the `ROS_HOME` environment variable it can be found in `$ROS_HOME/log/latest`.

#### Data Recording

Recording of any other type of ROS message (images, joint angles, ect.) can be
accomplished in OceanWATERS with the bag recorder node. In ROS, messages of any
type published by a topic can be recorded to a bag file, which can then be
played back in sequence using either rosbag play from the [command line](http://wiki.ros.org/rosbag/Commandline) or
with the [rqt_bag GUI](http://wiki.ros.org/rqt_bag). The data contained in the bag file can also be
analyzed or even modified using the [rosbag C++ and Python APIs](http://wiki.ros.org/rosbag/Cookbook).

To record a bag file in OceanWATERS the configuration files located in
`ow_simulator/ow_bag_recorder/config` should be set to the desired recording
settings. The bag recorder node will save messages published by any topic listed
in topics.yaml. The other configuration file, options.yaml, contains options to
customize the operation of the bag recorder node. A complete description of
these options can be found in the `ow_simulator/ow_bag_recorder/README.md`
file.

Once configuration files are set, launch the simulation using the method
described in 2.3 only set the `record_bag` flag to true.

```
roslaunch ow europa_terminator_workspace.launch record_bag:=true
```

A file with the extension ".bag.active" should now appear in your `~/.ros`
directory, or `$ROS_HOME`. When the simulation ends, this file's extension will
be changed to `.bag` and can now be analyzed or played back using the ROS
utilities described above.

Note that setting the options `record_all` and `node` to a value that's not their
default will override the topic list in topics.yaml.

