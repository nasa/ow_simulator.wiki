This section describes a simple high-level autonomy solution provided with
OceanWATERS, and provides basic usage instructions.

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

### Autonomy Package

OceanWATERS’ autonomy components are contained entirely in the `ow_autonomy` ROS
package. The `ow_autonomy` package is built by default when building OceanWATERS. 
It can also be individually built with the following command.

```
catkin build ow_autonomy
```

The central autonomy component is a ROS node named `autonomy_node` and is henceforth
referred to simply as the “autonomy node”. The PLEXIL executive is
embedded in the autonomy node, and accessed through the node’s interface and not directly.
The autonomy node interacts with different ROS nodes comprising the testbed,
found in different packages. It sends commands to, and reads telemetry from, the
simulated lander.

The following sections provide the essential instructions for the `ow_autonomy`
package and autonomy node. Additional details are found in the `README.md` files in
this package.

### PLEXIL Plans

PLEXIL is documented at its open-source portal, [Sourceforge](http://plexil.sourceforge.net). 
There is a reference manual covering the language, the PLEXIL executive, the
interfacing framework, and many other components of PLEXIL. We suggest that the
OceanWATERS user start here, and then proceed to examine the PLEXIL plans
provided with the testbed, referring to the PLEXIL documentation as needed.

PLEXIL plans for OceanWATERS are found in [ow_autonomy/src/plans](https://github.com/nasa/ow_autonomy/tree/master/src/plans).
New PLEXIL plans should be added to this directory. Plans need to be compiled and they
will be automatically compiled when the `ow_autonomy` package is built.<sup>1</sup>

OceanWATERS plans are encoded as `.plp` files. This variant of PLEXIL plan files
allows the definition and use of C language macros, and in particular the
`#include` and `#define` macros are useful, as PLEXIL does not support file
inclusion or named constants directly. Compiled PLEXIL plans have the extension
`.plx` <sup>2</sup> and are generated in following directory:

```
<ow_workspace>/devel/etc/plexil
```

A PLEXIL plan is executed by starting the autonomy node. 

### Autonomy Node

Converse to the previous sentence, starting the autonomy node always runs a PLEXIL plan. The autonomy node must be started _after_ the simulator is started. The following command will start the autonomy node with a simple demonstration plan:

```
roslaunch ow_autonomy autonomy_node.launch plan:="Demo.plx"
```

The `plan` argument must correspond to a file with the same base name but a `.plp` extension in the `ow_autonomy/src/plans`
directory. The `plan` argument is optional and defaults to `Demo.plx`, so the above command is equivalent to:

```
roslaunch ow_autonomy autonomy_node.launch
```

When the autonomy node starts, it executes the plan immediately. If and when the plan terminates, the autonomy node will continue to run, but no longer interact with the simulation in any way. To execute a new plan, the autonomy node must be restarted: type Control-C and repeat the `roslaunch` as described above.

The plans directory contains various test and demonstration plans (those
containing “Test” or “Demo” in their filename), and a Europa reference mission
plan, ReferenceMission1.plp. This plan, a substantive autonomy example, is run as
follows.

```
roslaunch ow_autonomy autonomy_node.launch plan:="ReferenceMission1.plx"
```

The `ReferenceMission1` plan is the root of a hierarchy of plans, all found in
the same directory. It is a simplification of the Sol 0 activities as described in
[JPL's Europa Lander study](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/). It exercises many of the lander's capabilities.  The README.md file in this directory describes other plans found there.

### Lander Operations

Plans interact with the lander by reading and reacting to telemetry, and
commanding lander operations. Telemetry is read through PLEXIL *lookups*, and
lander operations are invoked through PLEXIL *commands*.  The [plan-interface.h](https://github.com/nasa/ow_autonomy/blob/master/src/plans/plan-interface.h) file summarized all of the commands and lookups available.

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

PLEXIL commands and Lookups are handled by the Adapters listed in `plans/ow-config.xml`. Each adapter registers itself to handle specific commands and lookups, and the adapters are tried in the order listed. The final adapter "ow_adapter", which is implemented by `plexil-adapter/OwAdapter.cpp` is the default handler for anything that passes through, i.e. the domain-specific lookups and commands.

### Architecture

The following diagram illustrates the key artifacts of the `ow_autonomy` package and their relationships.

[[/images/ow_autonomy.jpg|ow_autonomy package]]

--------------------------------------------------------------------------------

1. Due to a build system deficiency, the `ow_autonomy` package must be
   rebuilt any time a new plan is added. This is not the case when an existing
   plan is edited.  To rebuild just the `ow_autonomy` package, perform these steps:
```
rm -r <ow_workspace>/build/ow_autonomy
catkin build ow_autonomy
```

2. Due to another build system deficiency, when PLEXIL `.plp` files are compiled, an intermediate file with `.ple` extension is generated and saved in the same directory as the `.plp` files.  They are _not_ automatically deleted when the ow_autonomy package is cleaned, but may be safely ignored, since the `.plp` files are recompiled whenever needed. 

--------------------------------------------------------------------------------

\[SDT2016\] [Europa Lander Science Definition Team Report](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/)

