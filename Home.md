Ocean Worlds Autonomy Testbed for Exploration Research and Simulation (OceanWATERS) - User Guide for Release 8
================================================================================================

The OceanWATERS User Guide describes the purpose, usage, and operating
environment of the OceanWATERS software. It is intended to help new users become
quickly familiar with and productive using OceanWATERS.

**_Scroll down for New Features in Release 8, and Upcoming Features in Release 9._**

Authors: Damiana Catanoso, Anjan Chakrabarty, Michael Dalal, Laurence Edwards, Jason Fugate, Chetan
Kulkarni, Lanssie Ma, Ussama Naal, Molly O’Connor, Thomas Stucky, Terence Welsh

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

# Overview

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

# New Features

This guide (wiki) documents Release 8.0 of OceanWATERS.  New features in this release are listed below.  

**Please note that this release requires you to update/install some software prerequisites.  The open-source GSAP is a new requirement, and your PLEXIL installation needs an update.  Instructions for both are found [here](https://github.com/nasa/ow_simulator/blob/master/oceanwaters/doc/setup_dev_env.md), in the GSAP and PLEXIL/Rebuilding Plexil sections, respectively.**

## Simulator

### ROS Actions
* Implemented all arm operations as ROS Actions (ROS Service implementation still exists).
  * ROS Actions uses plan concatenation for stitching together several plans. 
  * ROS Actions provides real-time feedback of the end effector position. 
  * In the event of planning failure or faults the action server handle the failures accordingly. 

### Fault Injection and Modeling
* New faults for Arms, Antenna, and Power System.
* Arm faults can be triggered during any arm operation.  Movement in Gazebo will stop immediately. 
* Antenna faults can also be triggered at any time, for pan and tilt. The faults between pan and tilt are agnostic of each other.
* Power system has 3 types of faults: low voltage, instantaneous capacity, and thermal fault. Effect on telemetry for each are defined in the power profiles.
* Faults are categorized, with corresponding ROS topics: system level, arm component, antenna component, and power system. Autonomy monitors each topic.

### Power Model
* Integrated power model for the battery, with prognostics provided by the open-source Generic Software Architecture for Prognostics (GSAP).  
* Telemetry for battery's state of charge, estimated remaining useful life, and temperature are published on ROS topics.

### Physical Lander Model
* Added a Force/Torque (F/T) sensor, to the dist_pitch joint of the arm.  F/T sensor is used for ground detection.

### Miscellaneous
* Researched and documented simulation speedup techniques.

## Autonomy
* Support for ROS Action-based lander operations (all ROS Service support removed).
* Revamped EuropaMission plan.
  * Includes the same excavation process at ReferenceMission1
  * Removes confusing steps, which were stubs
  * Fixes bugs found in Release 7
* New plan (ReferenceMisssion2) that illustrates basic power monitoring and power fault mitigation.
* Miscellaneous code cleanups and refactoring, including removal of some extraneous classes/files.
* Established stable PLEXIL open source version for OceanWATERS.

# Upcoming Features

(under construction)

The following features are planned for Release 9.  They are currently available on the `melodic-devel` branches of the OceanWATERS repositories.  This branch should be stable but is not as rigorously tested as the Release 8 based `master` branch.

--------------------------------------------------------------------------------

*Notices*

**Copyright**

Copyright © 2020-2021 United States Government as represented by the
Administrator of the National Aeronautics and Space
Administration. All Rights Reserved.

**Disclaimers**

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
