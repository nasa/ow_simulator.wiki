Ocean Worlds Autonomy Testbed for Exploration Research and Simulation
(OceanWATERS) - User Guide for Release 11
================================================================================================

The OceanWATERS User Guide describes the purpose, usage, and operating
environment of the OceanWATERS software. It is intended to help new users become
quickly familiar with and productive using OceanWATERS.

**_Scroll down for New Features in Release 11, and Upcoming Features
  in future release._**

Documentation authors: Damiana Catanoso, Anjan Chakrabarty, Michael
Dalal, Laurence Edwards, Jason Fugate, Anthony Koutroulis, Chetan
Kulkarni, Lanssie Ma, Ussama Naal, Molly O’Connor, Thomas Stucky,
Terence Welsh.

Wiki custodian: K. Michael Dalal, Project Lead for OceanWATERS, NASA
Ames Research Center

See the project's top level [README
file](https://github.com/nasa/ow_simulator/blob/master/README.md) for
a comprehensive list of present and past group members.

--------------------------------------------------------------------------------

* [Overview](#overview)
* [New Features](#new-features)
  - [Simulator](#simulator)
  - [Autonomy](#autonomy)
* [Upcoming Features](#upcoming-features)
* [Notices](#notices)
  - [Copyright](#copyright)
  - [Disclaimers](#disclaimers)

## Overview

[[/media/lander_europa.jpg|Caption]]

The OceanWATERS software was developed at NASA Ames Research Center (ARC) to
provide a virtual testbed for developing and maturing autonomy technologies
relevant to ocean worlds lander missions. In particular, it is intended to
support development of autonomy that enables “fail-active” operations: continued
operations without ground control intervention in the presence of sub-system
failures.

This virtual testbed simulator provides both environment (e.g., lighting and
surface material properties) and lander (hardware and software) simulation
capabilities. In addition, the virtual testbed provides a basic fault injection
framework, and state logging capabilities to provide system introspection. A
portion of the proposed Europa Lander mission is implemented as a concrete
example of a possible ocean worlds mission, but the testbed is architected to be
readily adaptable to other ocean worlds and lander configurations. While surface
conditions on ocean worlds are not known in great detail, the Europa environment
simulation is intended to embody the best current information available.

OceanWATERS is an open-source, cross-platform, modular, multi-process simulator.
It leverages the Robotic Operating System (ROS) for inter-process communication
and basic robotic and environment simulation capabilities. A reference autonomy
implementation is provided as an example to exercise the system, and can be
replaced or modified by the user.

OceanWATERS complements a physical testbed that was developed by the NASA Jet
Propulsion Laboratory (JPL). The two testbeds are developed collaboratively with
the intent that autonomy software developed for OceanWATERS should be readily
portable to the physical testbed and vice versa.

## New Features

The central theme of Release 11 is a lander operational interface
(commands, telemetry) that is more unified with JPL's Ocean World
Lander Autonomy Testbed (OWLAT), a physical testbed that compliments
OceanWATERS.  Please note that Release 11 implements mainly the
OceanWATERS side of the interface.  A follow-on minor release in the
near future will fully implement the OWLAT side.

New features in OceanWATERS Release 11 (compared to Release 10) are as follows.

**Please note that this release requires you to update your PLEXIL and
  GSAP installations.  Instructions are found
  [here](https://github.com/nasa/ow_simulator/blob/master/oceanwaters/doc/setup_dev_env.md).

### Simulator ([ow_simulator](https://github.com/nasa/ow_simulator))

#### ROS Actions

- The ow_lander action servers and robotic arm interface were largely refactored:
  - Most classes and methods were reworked as modules and moved into a
    Python package named ow_lander. Thus they can now be imported and
    used in other ROS packages.
- A framework for creating new ROS Actions that interface with the
  lander has been developed.
- The Python scripts that invoke each ROS action were renamed and
  modified for the updated actions.  They also now have detailed help
  messages.
- ROS Action error handling and logging were rewritten and made more
  consistent across commands.

#### Commands

- Existing commands have been unified with OWLAT's interface:
  - Unstow is replaced with ArmUnstow
  - Stow is replaced with ArmStow
  - Stop is replaced with ArmStop
  - Deliver is replaced with TaskDeliverSample
  - Discard is replaced with TaskDiscardSample
  - DigCircular is replaced with TaskScoopCircular
  - DigLinear is replaced with TaskScoopLinear
  - AntennaPanTiltAction is replaced with PanTiltMoveJoints
- New commands have been added:
  - ArmMoveCartesian - Moves the end-effector to the commanded pose.
  - ArmMoveCartesianGuarded - Moves the end-effector to the commanded
    pose and stops when resistance is encountered.
  - ArmMoveJointsGuarded - Sets position of all arm joints and stops
    when resistance is encountered.
  - ArmFindSurface - Pokes the surface with the end-effector.
  - CameraCapture - Captures images with both mast cameras.
  - CameraSetExposure - Sets the mast camera exposure level.
  - LightSetIntensity - Sets the intensity of either mast spotlights.
  - PanTiltMoveCartesian - Pans and tilts the lander mast to point the
    stereo-cameras at a point in space.
  - Pan - Changes only the pan position of the lander mast.
  - Tilt - Changes only the tilt position of the lander mast.
- There are still OceanWATERS-only commands, and some have been
  renamed:
  - DockIngestSampleAction is now DockIngestSample
  - Grind is now TaskGrind

#### Telemetry

- Existing telemetry has been unified with OWLAT's:
  - /faults/system_faults_status is replaced with /system_faults_status
  - /faults/arm_faults_status is replaced with /arm_faults_status
  - /faults/cam_faults_status is replaced with /camera_faults_status
  - /faults/power_faults_status is replaced with /power_faults_status
  - /faults/pt_faults_status is replaced with /pan_tilt_faults_status
  - /ft_sensor_dist_pitch is replaced with /arm_end_effector_force_torque
  - /joint_states is supplemented with /arm_joint_positions,
    /arm_joint_velocities, /arm_joint_torques, and /pan_tilt_position
  - /power_system_node/battery_temperature is replaced with /battery_temperature
  - /power_system_node/state_of_charge is replaced with /battery_state_of_charge
  - /power_system_node/remaining_useful_life is replaced with /battery_remaining_useful_life
  - /StereoCamera/points2 is supplemented with /camera_point_cloud
- New telemetry added:
  - /arm_tool - This topic exists to support OWLAT. When using
    OceanWATERS, the value will always be 4, which denotes the scoop
    end-effector.
  - /arm_joint_accelerations - Angular accelerations of each arm joint.
  - /arm_pose - Cartesian position of end-effector in the base_link frame.

#### Fault Injection and Modeling

- Improved camera fault detection.
- Refactored fault publishing code.

#### Physical Lander Model

- Improved pan/tilt operation: angle limits are enforced, angles are
  better compared and normalized.

#### Power System Model

- A long-standing bug in which battery remaining useful life went to 0
  within seconds of high power draw has been fixed by a newer version
  of GSAP (prognostics engine).

#### Automated Testing ####

- Refactored ROS Action call methods for rostest python scripts into a
  module.
- Created a Python script that statistically computes ROS Action
  Result expected values.

### Autonomy ([ow_autonomy](https://github.com/nasa/ow_autonomy))

- PLEXIL now commands the lander entirely through its ROS action
  interface; interfaces were developed or modified for all new and
  changed ROS actions.

### Miscellaneous

- Numerous bug fixes and small enhancements throughout system.


## Upcoming Features

The following features are planned for an upcoming minor release 11.1:

- PLEXIL interface to OWLAT Sim 5.3
- A significantly refactored and reorganized ow_plexil package

The following features are planned for Release 12 in late summer or
fall 2023.  They are currently available on the `noetic-devel`
branches of the OceanWATERS repositories.  While the `noetic-devel`
branch should be usable, it is not assuredly stable since it has not
been as rigorously tested as the Release 11 based `master` branch.

- TBD


--------------------------------------------------------------------------------

## Notices

### Copyright

Copyright © 2020-2023 United States Government as represented by the
Administrator of the National Aeronautics and Space
Administration. All Rights Reserved.

### Disclaimers

*No Warranty*: THE SUBJECT SOFTWARE IS
PROVIDED "AS IS" WITHOUT ANY WARRANTY OF ANY KIND, EITHER EXPRESSED, IMPLIED, OR
STATUTORY, INCLUDING, BUT NOT LIMITED TO, ANY WARRANTY THAT THE SUBJECT SOFTWARE
WILL CONFORM TO SPECIFICATIONS, ANY IMPLIED WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, OR FREEDOM FROM INFRINGEMENT, ANY WARRANTY
THAT THE SUBJECT SOFTWARE WILL BE ERROR FREE, OR ANY WARRANTY THAT
DOCUMENTATION, IF PROVIDED, WILL CONFORM TO THE SUBJECT SOFTWARE. THIS AGREEMENT
DOES NOT, IN ANY MANNER, CONSTITUTE AN ENDORSEMENT BY GOVERNMENT AGENCY OR ANY
PRIOR RECIPIENT OF ANY RESULTS, RESULTING DESIGNS, HARDWARE, SOFTWARE PRODUCTS
OR ANY OTHER APPLICATIONS RESULTING FROM USE OF THE SUBJECT SOFTWARE. FURTHER,
GOVERNMENT AGENCY DISCLAIMS ALL WARRANTIES AND LIABILITIES REGARDING THIRD-PARTY
SOFTWARE, IF PRESENT IN THE ORIGINAL SOFTWARE, AND DISTRIBUTES IT "AS IS."

*Waiver and Indemnity*: RECIPIENT AGREES TO WAIVE ANY AND ALL CLAIMS AGAINST THE
UNITED STATES GOVERNMENT, ITS CONTRACTORS AND SUBCONTRACTORS, AS WELL AS ANY
PRIOR RECIPIENT. IF RECIPIENT'S USE OF THE SUBJECT SOFTWARE RESULTS IN ANY
LIABILITIES, DEMANDS, DAMAGES, EXPENSES OR LOSSES ARISING FROM SUCH USE,
INCLUDING ANY DAMAGES FROM PRODUCTS BASED ON, OR RESULTING FROM, RECIPIENT'S USE
OF THE SUBJECT SOFTWARE, RECIPIENT SHALL INDEMNIFY AND HOLD HARMLESS THE UNITED
STATES GOVERNMENT, ITS CONTRACTORS AND SUBCONTRACTORS, AS WELL AS ANY PRIOR
RECIPIENT, TO THE EXTENT PERMITTED BY LAW. RECIPIENT'S SOLE REMEDY FOR ANY SUCH
MATTER SHALL BE THE IMMEDIATE, UNILATERAL TERMINATION OF THIS AGREEMENT.
