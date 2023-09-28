Ocean Worlds Autonomy Testbed for Exploration Research and Simulation
(OceanWATERS) - User Guide for Release 12
================================================================================================

The OceanWATERS User Guide describes the purpose, usage, and operating
environment of the OceanWATERS software. It is intended to help new users become
quickly familiar with and productive using OceanWATERS.

**_Scroll down for New Features in Release 12, and Upcoming Features
  in future release._**

Wiki custodian: K. Michael Dalal, Project Lead for OceanWATERS, NASA
Ames Research Center

Documentation authors: Liam Carr, Damiana Catanoso, Anjan Chakrabarty,
Michael Dalal, Laurence Edwards, Jason Fugate, Anthony Koutroulis,
Chetan Kulkarni, Lanssie Ma, Ussama Naal, Molly O’Connor, Thomas
Stucky, Terence Welsh.

See the project's top level [CONTRIBUTORS
file](https://github.com/nasa/ow_simulator/blob/master/CONTRIBUTORS.md)
for a comprehensive list of present and past group members.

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

![](./media/lander_europa.jpg)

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

# New Features

New features in OceanWATERS Release 12 (compared to Release 11) are as follows.

**Please note that this release requires you to update your PLEXIL
  installations.  Instructions are found
  [here](https://github.com/nasa/ow_simulator/blob/master/oceanwaters/doc/setup_dev_env.md).

## Simulator ([ow_simulator](https://github.com/nasa/ow_simulator))

### General

- Improvements and refinements to many ROS action scripts.
  - For pose commanding arm actions, the relative flag now interprets
    the pose as additive within the selected frame.
- Improved arm trajectory planning.
  - Refactored arm trajectory planner.
  - Improved trajectory and goal error reporting.
  - Improved depth accuracy of dig commands.
- Improved digging fidelity.
  - New Balovnev-based digging model.
  - Increase in regolith collection.
- Various topic publication rates were corrected to be more consistent.
- Several improvements and fixes in graphics.
  - Fixed dynamic terrain coordinate system mistakes, leading to
    terrain holes with incorrect poses.
- Expanded coverage of automated tests to nearly all lander commands.

### Fault Injection and Modeling

- New power system faults
  - Battery node disconnection, which disconnects some nodes of the
    battery pack and distributes power load across remainder.
  - Artificial power faults, which force the predictions into states
    that trigger their associated fault flags. Unrealistic behavior,
    but important for testing.
    - Low state-of-charge
    - Instantaneous capacity loss
    - Thermal failure
- Updated custom fault profile formatting for simplicity.

### Power System Model

- Single-cell battery model upgraded to a multi-cell model.
  - Maximum power draw significantly increased; power consumption is
    distributed across four 6S1P models.
  - Battery lifetime is now much higher.
  - Runtime configuration of many new aspects of the power system.
- Significant improvements to mechanical power application.
- Option to control the performance load of the power system, from
  increasing the number of simulated nodes to disabling the power
  system altogether.

## Autonomy ([ow_autonomy](https://github.com/nasa/ow_autonomy))

- ow_plexil package upgraded to use PLEXIL v6 (PLEXIL 4.6 will no longer work).
- Complete PLEXIL interface to JPL's OWLAT Simulator (actions,
  telemetry), with new and refactored test plans.
- Greatly refactored and reorganized PLEXIL adapter and plan directories.
- Fault dependencies framework and demonstration plan.
- System health monitor and demonstration plan.
- New PLEXIL commands for stochastically injecting and clearing faults.
- Many PLEXIL plan improvements.
- A new script ow-compile-plan  for compiling a single PLEXIL plan.
  - Much faster than catkin build and allows plan editing while
    running ow-plexil launches.

## Miscellaneous

- Numerous bug fixes and small enhancements throughout system.


# Upcoming Features

The following features are planned for Release 13, sometime in 2024.
They are currently available on the `noetic-devel` branches of the
OceanWATERS repositories.  While the `noetic-devel` branch should be
usable, it is not assuredly stable since it has not been as rigorously
tested as the Release 12 based `master` branch.

- TBD


--------------------------------------------------------------------------------

# Notices

## Copyright

Copyright © 2020 United States Government as represented by the
Administrator of the National Aeronautics and Space
Administration. All Rights Reserved.

## Disclaimers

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
