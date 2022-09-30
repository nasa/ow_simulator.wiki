Ocean Worlds Autonomy Testbed for Exploration Research and Simulation
(OceanWATERS) - User Guide for Release 10
================================================================================================

The OceanWATERS User Guide describes the purpose, usage, and operating
environment of the OceanWATERS software. It is intended to help new users become
quickly familiar with and productive using OceanWATERS.

**_Scroll down for New Features in Release 10, and Upcoming Features in Release 11._**

Authors: Damiana Catanoso, Anjan Chakrabarty, Michael Dalal, Laurence Edwards,
Jason Fugate, Chetan Kulkarni, Lanssie Ma, Ussama Naal, Molly O’Connor, Thomas
Stucky, Terence Welsh.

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

New features in OceanWATERS Release 10 (compared to Release 9) are as follows.

**Please note that this release requires you to update your PLEXIL installation.  Instructions are found [here](https://github.com/nasa/ow_simulator/blob/master/oceanwaters/doc/setup_dev_env.md), in the PLEXIL/Rebuilding Plexil sections.**

### Simulator ([ow_simulator](https://github.com/nasa/ow_simulator))

#### ROS Actions

- New action DockIngestSample to "ingest" sample delivered to the dock.
- New actions ArmMoveJoint and ArmMoveJoints for joint-level arm commanding.
- New action Stop to stop the arm during any phase of its planning or motion.
- Refactored old Deliver action into separate Deliver and Discard actions.

#### Fault Injection and Modeling

- The previous three power fault injection types (low state-of-charge, thermal
  fault, instantaneous capacity loss) have been replaced by two, more general,
  kinds of injectable power faults:
  - An instant high power draw can be injected and adjusted dynamically.
  - A custom fault option allows users to create their own fault profiles and
    inject them as desired.
- Option to allow arm motion with locked joint after fault is injected.  (Note:
  not fully characterized or thoroughly tested).

#### Physical Lander Model

- Joint limits were specified and added to each of the 6 arm joints and two
  antenna joints.

#### Lander-Environment Interaction

- Regolith that contacts the terrain is automatically removed. 
- Regolith can be removed by the DockIngestSample action to simulate sample
  ingestion. 
- ow_regolith services reworked: both are now named /ow_regolith/spawn_regolith 
  and /ow_regolith/remove_regolith .
- A Balovnev-based force model was added as a Gazebo plugin to simulate forces
  on the scoop during digging.
- Improvements to the GuardedMove operation.
- The ow_dynamic_terrain package now correctly modifies normal maps upon
  digging.

#### Automated Testing ####

- terrain_interaction.test  added to test sample acquisition, dumping, and
  delivery.
- arm_check.test  is now arm_check_service.test , and support for it has been
  discontinued just as it has been for arm ROS services. 
- arm_check_action.test  to test the action versions of the same arm operation
  covered in arm_check_service.test .

#### Miscellaneous

- Fixed black image with lens flare.
- Updated camera noise formula.
- Many miscellaneous fixes throughout code base.

### Autonomy ([ow_autonomy](https://github.com/nasa/ow_autonomy))

- The `ow_plexil` package is now built on a newer version of PLEXIL, 4.6 (though
  must use the `OceanWATERS-v10.0` git tag).
- ow_plexil package works with ROS Noetic version of JPL's OWLAT simulator.
- ROS action goal state has been exposed to PLEXIL.
- PLEXIL interface to new lander operations ArmMoveJoint(s), along with test
  plans.
- PLEXIL interface to lander light intensity.

## Upcoming Features

The following features are planned for Release 11.  They are currently available
on the `noetic-devel` branches of the OceanWATERS repositories.  This branch
should be stable but is not as rigorously tested as the Release 10 based
`master` branch.

- New ROS action SetLightIntensity

--------------------------------------------------------------------------------

## Notices

### Copyright

Copyright © 2020-2022 United States Government as represented by the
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
