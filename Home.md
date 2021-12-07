Ocean Worlds Autonomy Testbed for Exploration Research and Simulation (OceanWATERS) - User Guide for Release 9
================================================================================================

The OceanWATERS User Guide describes the purpose, usage, and operating
environment of the OceanWATERS software. It is intended to help new users become
quickly familiar with and productive using OceanWATERS.

**_Scroll down for New Features in Release 9, and Upcoming Features in Release 10._**

Authors: Damiana Catanoso, Anjan Chakrabarty, Michael Dalal, Laurence Edwards, Jason Fugate, Chetan
Kulkarni, Lanssie Ma, Ussama Naal, Molly O’Connor, Thomas Stucky, Terence Welsh, 

Custodian: K. Michael Dalal, Project Lead, NASA Ames Research Center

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

This virtual testbed simulator provides both environment (e.g.,
lighting and surface material properties) and lander (hardware and
software) simulation capabilities. In addition, the virtual testbed
provides a basic fault injection framework, and state logging
capabilities to provide system introspection. A portion of the
proposed Europa Lander mission is implemented as a concrete example of
a possible ocean worlds mission, but the testbed is architected to be
readily adaptable to other ocean worlds and lander
configurations. While surface conditions on ocean worlds are not known
in great detail, the Europa environment simulation is intended to
embody the best current information available.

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

This guide (wiki) documents Release 9.0 of OceanWATERS.  New features in this release are listed below.  

**Please note that this release requires you to update/install some software prerequisites.  The open-source GSAP is a new requirement, and your PLEXIL installation needs an update.  Instructions for both are found [here](https://github.com/nasa/ow_simulator/blob/master/oceanwaters/doc/setup_dev_env.md), in the GSAP and PLEXIL/Rebuilding Plexil sections, respectively.**

### Platform

OceanWATERS 9 is released under ROS Noetic.

### Simulator

Major changes made to the [ow_simulator](https://github.com/nasa/ow_simulator) package for Release 9.0 categorized by subsystem.

#### ROS Actions

- ROS Action goal values can be specified on the command line in the action client scripts.
- ROS Action support has been added to Antenna Pan and Tilt.
- ROS Action code has been refactored to be more efficient and compact.

#### Fault Injection and Modeling

- The System Fault Detection code now resides in a module (*ow_fault_detection*) that is distinct from the Simulator Fault Injection module (*ow_fault_injection*). 
- The set of Arm Faults and Antenna mechanical faults are restricted to Joint Locking.
  - This fault can be applied individually to each joint, however, the default system response is to halt the movement of the entire arm.

#### Power Model

- No major features were implemented in this release with regard to the Power Model. Check caveats for issues identified during system tests for this release.

#### Physical Lander Model

- The Sample Bin has been redesigned to hold collected samples.
- Scoop collision model was rebuilt to work around an issue where particles would fall through the bottom.
- An interface was added for adjusting the intensity of the left and right antenna-mounted lights individually.  They can be set in the range 0.0 (off) to 1.0 (full intensity).

#### Lander **Environment Interaction**

- Modifications of the terrain with the scoop end-effector now result in particles filling the scoop.
  - Launch files must be launched with sim_regolith:=true for this to work.

#### Miscellaneous

- Sample Delivery Arm Movement revised to ensure samples are successfully dropped into the Sample Bin (Applies to the ROS Service Interface).
  - The `rosservice call /arm/sample_delivery` no longer takes arguments.
- Introduced the first set of automated tests using ROS Test. There are 3 separate tests that can be found in ow_sim_tests, these are:
  - arm_check.test: Performs rigorous checks of all arm movements on the arm using the ROS Service Interface
  - ft_sensor.test: Validates the behavior of the Force/Torque sensor
  - fps_monitor.test: Checks the frame rate of the simulator is above a certain threshold value (45 fps)

### Autonomy

Major changes made to the [ow_autonomy](https://github.com/nasa/ow_autonomy) package for Release 9.0.

- PLEXIL interface to JPL's OWLAT Simulator
  - NOTE: pending release of ROS Noetic version of OWLAT; tested only in ROS Melodic.
  - All OWLAT commands and telemetry are supported
  - OceanWATERS and OWLAT have separate plans; the latter are in `ow_plexil/src/plans/owlat`
- Significant refactoring and renaming in the `ow_autonomy` repository
  - ow_autonomy package is now ow_plexil package
  - "autonomy node" is now the "executive node"
  - autonomy_node.launch is now ow_exec.launch (with owlat_exec.launch for OWLAT)
- PLEXIL plan selection interface
  - Executive node no longer needs restarting to run a new plan. 
  - New GUI in RQT that allows plans to be staged and executed in sequence, with status feedback
  - New terminal interface
    - Prompts for new plan when no plan is executing.
    - Command-line specification of plan is optional.
    - No default plan (used to be `Demo.plx)`.

## Upcoming Features

(under construction)

The following features are planned for Release 10.  They are currently in development on the `noetic-devel` branches of the OceanWATERS repositories.  This branch should be stable but is not as rigorously tested as the Release 9 based `master` branch.

--------------------------------------------------------------------------------

## Notices

### Copyright

Copyright © 2020-2021 United States Government as represented by the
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
