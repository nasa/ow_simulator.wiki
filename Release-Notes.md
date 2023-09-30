This file is a compilation of OceanWATERS release features, in reverse
chronological order.

* [Upcoming Release](#upcoming-release)
* [Release 12](#release-12)
* [Release 11](#release-11)
* [Release 10](#release-10)
* [Release 9](#release-9)
* [Older Releases](#older-releases)

# Upcoming Release

The following features are planned for Release 13, sometime in 2024.
They are currently available on the `noetic-devel` branches of the
OceanWATERS repositories.  While the `noetic-devel` branch should be
usable, it is not assuredly stable since it has not been as rigorously
tested as the Release 12 based `master` branch.

- TBD

# Release 12 (current release)

**This release requires you to update your PLEXIL installations.
  Instructions are found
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

# Release 11

To be completed.

# Release 10

To be completed.

# Release 9

To be completed.

# Older Releases

To be completed.
