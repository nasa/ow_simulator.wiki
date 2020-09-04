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

### Autonomy Package and ROS Node

OceanWATERS’ autonomy components are contained entirely in the ow\_autonomy ROS
package. The ow\_autonomy package is built by default when building OceanWATERS,
if PLEXIL has been installed. It can also be individually built with the
command:

> catkin build ow\_autonomy

The central autonomy component is a ROS node named autonomy\_node and is simply
referred to as the “autonomy node” in the following. The PLEXIL executive is
embedded in the autonomy node, and accessed only through the node’s interface.
The autonomy node interacts with different ROS nodes comprising the testbed,
found in different packages. It sends commands to, and reads telemetry from, the
lander; and exchanges messages with a simulated Earth ground station node (in
development as of this writing).

The following sections provide the essential instructions for the ow\_autonomy
package and autonomy node. Additional details are found in the README files in
this package.

### PLEXIL Plans

PLEXIL is fully documented on its open-source portal at http://plexil.sourceforge.net. This website,
a wiki, includes a reference manual covering the language, its executive, its
interfacing framework, and many other components of PLEXIL. We suggest that the
OceanWATERS user start here, and then proceed to examine the PLEXIL plans
provided with the testbed, referring to the online reference manual as needed.

All PLEXIL plans for OceanWATERS are found in ow\_autonomy/src/plans. New PLEXIL
plans should only be added to this directory. Plans need to be compiled and they
will be automatically compiled when ow\_autonomy is rebuilt.<sup>1</sup>

OceanWATERS plans are encoded as .plp files. This variant of PLEXIL plan files
allows the definition and use of C language macros, and in particular the
\#include and \#define macros are useful, as PLEXIL does not support file
inclusion or named constants directly. Compiled PLEXIL plans have the extension
.plx and are generated in the build tree of your workspace.

A PLEXIL plan is executed by starting the autonomy node. Conversely, starting
the autonomy node always runs a PLEXIL plan. The autonomy node must be started
after the testbed is started. The following command will start the autonomy node
with a simple demonstration plan:

> $ roslaunch ow\_autonomy autonomy\_node.launch plan:="MoveGuardedDemo.plx"

The plan argument must correspond to a file with a .plp extension in the plans
directory that has been compiled by building the ow\_autonomy package (i.e., the
same base file name, but with a .plx extension). The plan argument is optional.
Without it, the default demonstration plan Demo.plx is executed.

When the autonomy node starts, it
executes the plan immediately. If and when the plan terminates, the autonomy
node will continue to run, but not do anything. No other plan can be run without
restarting the node.<sup>2</sup>

The plans directory contains various test and demonstration plans (those
containing “Test” or “Demo” in their filename), and a Europa reference mission
plan, EuropaMission.plp. This plan, a substantive autonomy example, is run as
follows.

> $ roslaunch ow\_autonomy autonomy\_node.launch plan:="EuropaMission.plx"

The EuropaMission plan is the root of a large hierarchy of plans, all found in
the same directory. It is based on a 20-day Europa lander reference mission
developed at JPL and exercises all the lander’s capabilities.

### Lander control

Plans interact with the lander by reading and reacting to telemetry, and
commanding lander operations. Telemetry is read through PLEXIL *lookups*, and
lander operations are invoked through PLEXIL *commands*. A dictionary of
available commands and telemetry is given in [Appendix D](Appendices.md).

Lander operations are implemented in three different ways in the simulator:

1.  As ROS Actions

2.  As ROS Services

3.  Using ad hoc message publishing on ROS topics

The PLEXIL interface abstracts all of these as simply PLEXIL commands; the user
need not be concerned with the underlying representation. Multiple PLEXIL
commands can be run in sequence or concurrently. So, for example, it is possible
to perform an imaging operation while simultaneously operating the lander arm,
using a uniform interface.

### Reference mission plan

A PLEXIL plan modeling the Europa reference mission \[SDT2016\] is provided as a
complete autonomy example, and exercises all the features of the lander. It is
found in ow\_autonomy/src/plans/EuropaMission.plp. At the time of this writing,
this plan is being refined and fleshed out. Further documentation will be
provided when available.

### Potential autonomy extensions

Simulation of new lander plans or plan modifications uploaded from ground
control is possible, though this hasn’t been explored. It would require the
feature mentioned in footnote 12. In addition, PLEXIL plans could be generated
by an onboard planner, but automated planning for OceanWATERS has not yet been
explored.

In general, various kinds of AI engines could be integrated into the autonomy
node, supplementing or even replacing the plan execution provided by PLEXIL.

--------------------------------------------------------------------------------

1. Due to a build system deficiency, the ow\_autonomy package must be
   rebuilt any time a new plan is added. This is not the case when an existing
   plan is edited.

2. A feature allowing plans to be loaded at any time after starting the
   autonomy node is planned.

--------------------------------------------------------------------------------

\[SDT2016\] [Europa Lander Science Definition Team Report](https://europa.nasa.gov/resources/58/europa-lander-study-2016-report/)

