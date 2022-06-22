This chapter describes a simple high-level autonomy solution provided with
OceanWATERS, and provides basic usage instructions.

Table of Contents
=================

* [Approach](#approach)
* [Autonomy Repository](#autonomy-repository)
* [ow_plexil Package](#ow_plexil-package)
* [PLEXIL Plans](#plexil-plans)
* [PLEXIL Plan Selection](#plexil-plan-selection)
* [Existing Plans](#existing-plans)
* [Lander Operations](#lander-operations)
* [PLEXIL Interface Configuration](#plexil-interface-configuration)
* [Architecture](#architecture)


### Approach

As an autonomy testbed, it is not in the scope of the OceanWATERS project to
develop a comprehensive autonomy solution for ocean world surface missions. In
consequence, this release offers only basic autonomy capabilities that exercise
the testbed and provide baseline functionality. The approach is a basic one:
autonomy is provided by an onboard executive that executes onboard automation
plans. PLEXIL is an open-source plan specification language and executive,
chosen for this purpose because of the development team’s expertise (some were
among PLEXIL’s early developers), its success in prior NASA autonomy efforts,
and its suitability for basic Ocean Worlds lander autonomy as demonstrated in
early prototypes.

The concept of operations envisioned for this approach has the entirety of
high-level autonomy needed for a given ocean world mission encoded in PLEXIL
plans resident on the lander and activated after the lander becomes operational
on the surface of the world. A single top-level plan would be loaded and
executed when the PLEXIL executive starts.

### Autonomy Repository

OceanWATERS’ autonomy components are contained entirely in the [ow_autonomy
repository](http://github.com/nasa/ow_autonomy).  At present there is just one
package in this repository, containing the PLEXIL plan executive and plans.

### ow_plexil Package

The `ow_plexil` package contains the PLEXIL executive and sample PLEXIL plans
for OceanWATERS. This package is built by default when building OceanWATERS.  It
can also be individually built with the following command.

```
catkin build ow_plexil
```

The central autonomy component is a ROS node named `ow_exec_node` and is
henceforth referred to simply as the “executive node”. The PLEXIL executive is
embedded in the executive node, and accessed through the node’s interface and not
directly.  The executive node interacts with different ROS nodes comprising the
testbed, found in different packages. It sends commands to, and reads telemetry
from, the simulated lander.

The following sections provide the essential instructions for the `ow_plexil`
package and executive node. Additional details are found in the `README.md` files in
this package.

### PLEXIL Plans

PLEXIL is documented at its open-source portal, [Sourceforge](http://plexil.sourceforge.net).
There is a reference manual covering the language, the PLEXIL executive, the
interfacing framework, and many other components of PLEXIL. We suggest that the
OceanWATERS user start here, and then proceed to examine the PLEXIL plans
provided with the testbed, referring to the PLEXIL documentation as needed.

PLEXIL plans for OceanWATERS are found in [ow_plexil/src/plans](https://github.com/nasa/ow_autonomy/tree/master/ow_plexil/src/plans).
New PLEXIL plans should be added to this directory. Plans need to be compiled and they
will be automatically compiled when the `ow_plexil` package is built.<sup>1</sup>

OceanWATERS plans are encoded as `.plp` files. This variant of PLEXIL plan files
allows the definition and use of C language macros, and in particular the
`#include` and `#define` macros are useful, as PLEXIL does not support file
inclusion or named constants directly. Compiled PLEXIL plans have the extension
`.plx` <sup>2</sup> and are generated in following directory:

```
<ow_workspace>/devel/etc/plexil
```

The executive node is normally started as part of the `ow_exec.launch` file:

```
roslaunch ow_plexil ow_exec.launch
```

### PLEXIL Plan Selection

There are three ways that PLEXIL plans can be selected for execution: the
Terminal Plan Selection interface, the GUI Plan Selection interface, and launch
file option.

1. The Terminal Plan Selection interface is fairly straightforward. The terminal
prompts for a valid `.plx` plan name and it will execute it before prompting you
again.  

```
[ INFO]: Starting PLEXIL executive node... 
[ INFO]: Executive node started, ready for PLEXIL plans.

Enter any additional plan to be run (or use the GUI):
```

2. The GUI Plan Selection interface provides a bit more control and information
over what plans have been run and their current status. It is brought up in the
`rqt` viewer as a plugin when the simulator side launch file is started (e.g.
`europa_terminator_workspace.launch`) but will not be able to function until the
`ow_exec.launch file` has begun.

[[/images/plan-selection.png|Plan Selection GUI]]

The _Plan List_ column contains all available plans.  A plan is staged for execution by selecting it and clicking "Add".  A staged plan may be removed by selecting it and clicking "Remove".  _Staged Plans_ are sent for execution in the order listed; this order may be changed by selecting plans and clicking "Move Up" or "Move Down".  The status of each plan is shown in the _Active Plans_ column, and this list may be cleared with the "Clear" button.

3. Finally, an optional `plan:=` paramater can be passed to the launch file to
immediately begin running a given plan before the terminal prompt is shown, e.g.

```
roslaunch ow_plexil ow_exec.launch plan:="ReferenceMission1.plx"
```

A PLEXIL plan specified via the `plan` argument, or entered at the terminal
prompt, must correspond to a file with the same base name but a `.plp` extension
in the `ow_plexil/src/plans` directory.

Currently PLEXIL plans that require input arguments (have interface variables)
cannot be run at the top level by any of these means.  They will return as
"FAILED" in the Plan Selection GUI.


### Existing Plans

The `plans` directory contains various test and demonstration plans (those
containing “Test” or “Demo” in their filename), and a Europa reference mission
plan, `ReferenceMission1.plp`. This plan, a substantive autonomy example, is
the root of a hierarchy of plans, all found in
the same directory. It is a simplification of the Sol 0 activities as described
in [JPL's Europa Lander
study](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/). It
exercises many of the lander's capabilities.  The README.md file in this
directory describes other plans found there.

### Lander Operations

Plans interact with the lander by reading and reacting to telemetry, and
commanding lander operations. Telemetry is read through PLEXIL *lookups*, and
lander operations are invoked through PLEXIL *commands*.  The
[plan-interface.h](https://github.com/nasa/ow_autonomy/blob/master/ow_plexil/src/plans/plan-interface.h)
file summarized all of the commands and lookups available.

Lander operations can be implemented in three different ways in the simulator:

1.  As ROS Actions

2.  As ROS Services

3.  Using ad hoc message publishing on ROS topics

The PLEXIL interface abstracts all of these as simply PLEXIL commands; the user
need not be concerned with the underlying representation. Multiple PLEXIL
commands can be run in sequence or concurrently. So, for example, it is possible
to perform an imaging operation while simultaneously operating the lander arm
using a uniform interface.

### PLEXIL Interface Configuration

PLEXIL commands and Lookups are handled by the Adapters listed in
`plans/ow-config.xml`. Each adapter registers itself to handle specific commands
and lookups, and the adapters are tried in the order listed. The final adapter
"ow_adapter", which is implemented by `plexil-adapter/OwAdapter.cpp` is the
default handler for anything that passes through, i.e. the domain-specific
lookups and commands.

### Architecture

The following diagram illustrates the key artifacts of the `ow_plexil` package
and their relationships.

[[/images/ow_autonomy.jpg|ow_plexil package]]

--------------------------------------------------------------------------------

1. Due to a build system deficiency, the `ow_plexil` package must be
   rebuilt any time a new plan is added. This is not the case when an existing
   plan is edited.  To rebuild just the `ow_plexil` package, perform these steps:
```
rm -r <ow_workspace>/build/ow_plexil
catkin build ow_plexil
```

2. Due to another build system deficiency, when PLEXIL `.plp` files are
compiled, an intermediate file with `.ple` extension is generated and saved in
the same directory as the `.plp` files.  They are _not_ automatically deleted
when the ow_plexil package is cleaned, but may be safely ignored, since the
`.plp` files are recompiled whenever needed.

--------------------------------------------------------------------------------

\[SDT2016\] [Europa Lander Science Definition Team
Report](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/)
