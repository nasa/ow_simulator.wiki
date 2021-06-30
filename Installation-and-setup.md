The following instructions assume familiarity with Unix/Linux and the Bash shell
command line.

System Requirements
-------------------

The minimum recommended hardware configuration is as follows:

-   2.0 GHz quad core x86-64 CPU
-   16 GB memory
-   Nvidia graphics card. GeForce GTX 750-Ti, GeForce GTX 960M, Quadro M1200, or
    better.

The following minimum software set is required to build and run OceanWATERS
(version numbers and identifiers are listed where specific versions are
required):

-   The Ubuntu 18.04 (Bionic) Linux operating system, with:
   -   The Bash command shell
   -   The git version control system
   -   *Virtual machines* (e.g., VMware, Parallels, VirtualBox) work to some
    degree, but tend to have limited graphics support. They are not recommended
    for OceanWATERS testbed development.
-   The Robot Operating System (ROS), Melodic Morenia distribution, with:
   -   Gazebo 9.13
   -   The Catkin build system

In addition to the above software, it is highly recommended that the following
optional software be installed for initial familiarization and development with
the OceanWATERS testbed:

-   The Plan Execution Interchange Language (PLEXIL), a plan language and executive

Installation
------------

In the following instructions, we assume the default command shell is Bash.

### PLEXIL

The OceanWATERS distribution includes an autonomy module (ow_autonomy) that at present
depends on PLEXIL, an open-source plan authoring language and autonomy executive (see
[*http://plexil.sourceforge.net/wiki/index.php/Main_Page*](http://plexil.sourceforge.net/wiki/index.php/Main_Page)).

For use within OceanWATERS, PLEXIL must be installed *prior* to building
OceanWATERS. PLEXIL binary and source downloads are available at 
[https://sourceforge.net/projects/plexil](https://sourceforge.net/projects/plexil).

See [Appendix C](Appendices.md) for detailed PLEXIL installation instructions.

### ROS

Installation of OceanWATERS requires prior installation of ROS Melodic. ROS
binary downloads for Ubuntu Linux are available at
[http://wiki.ros.org/ROS/Installation](http://wiki.ros.org/ROS/Installation),
and instructions for installing ROS are available at 
[http://wiki.ros.org/melodic/Installation/Ubuntu](http://wiki.ros.org/melodic/Installation/Ubuntu).

By default, ROS is installed in `/opt/ros/release`. In the following
installation instructions, we assume that ROS is installed in `/opt/ros/melodic`.

#### ROS Workspace Setup

Installation of OceanWATERS requires creation of a ROS *workspace* – a directory
where you can build multiple, interdependent ROS packages
([*http://wiki.ros.org/catkin/workspaces*](http://wiki.ros.org/catkin/workspaces)).
ROS provides custom tools, *catkin* and *wstool*, to manage, build, and install
ROS packages in a workspace. [Catkin](https://wiki.ros.org/catkin) is a build system that sits on top of
the CMake build system ([*https://cmake.org*](https://cmake.org)) and wstool is
a meta–version control system tool that allows you to manage multiple source
repositories.

To create a ROS workspace for OceanWATERS first use the setup.bash script
provided in the ROS installation to set required ROS environment variables:

> source /opt/ros/melodic/setup.bash

For convenience users may want to add the above command to their ~/.bashrc
file.

Next create a workspace directory for OceanWATERS with a src subdirectory, and
go to the src subdirectory:

> mkdir -p oceanwaters_ws/src
>
> cd oceanwaters_ws/src

Then checkout the top level OceanWATERS git repository:

> git clone https://github.com/nasa/OceanWATERS

ROS’ wstool will be used to checkout additional repositories containing the
source code files making up OceanWATERS. The wstool utility will look for a
file, `oceanwaters_ws/src/.rosinstall`, that contains a list of repositories to
check out or update. The OceanWATERS repository contains a number of `.rosinstall`
files for different uses. Create a link to the default repository list:

> ln -s oceanwaters/workspaces/oceanwaters_v1.rosinstall .rosinstall

Note: if use of the provided autonomy module is not desired, and PLEXIL is not
installed, comment out or remove the line referencing the `ow_autonomy` repository
in `oceanwaters_v1.rosinstall` to avoid build errors.

Now use wstool to checkout/update the source code:

> wstool up

The workspace will be built using catkin. Go to the top-level workspace
directory and execute the catkin build command:

> cd ..
>
> catkin build

Finally set OceanWATERS specific environment variables using the provided
script:

> source devel/setup.bash

At this point you should see Gazebo related variables such as
`GAZEBO_MODEL_PATH` set in your environment.
