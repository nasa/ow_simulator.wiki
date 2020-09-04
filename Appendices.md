Appendix A
----------

### Battery Modeling

In order to predict onboard End Of Discharge (EOD) as defined by a voltage
cutoff value, the battery model computes voltage as a function of time given the
current drawn from the battery. This simulation uses a lumped-parameter ordinary
differential equation form, which is efficient and accurate enough for online
prognostics. The model specifically is for single Li-ion 18650 batteries with an
average nominal voltage of 3.7 V and nominal capacity of 2200 mA·h; however, the
model is still general enough that with some modifications it may be applied to
different battery chemistries. The battery pack is made up of several of these
standard Li-ion cells in series-parallel configuration to achieve required
voltage and current ratings.

### Prognostics Architecture

The goal for a prognostics implementation is to predict accurately the
occurrence of a defined event E with respect to the states, parameters, and
inputs of the system. An event as the earliest instant that some event threshold
<img src="media/image4.png" width="184" height="13" />,

where <img src="media/image7.png" width="70" height="17" /> changes from the
value 0 to 1. That is, the time of the event k~E~ at some time of prediction
k~P~ is defined as

<img src="media/image6.png" width="392" height="17" />

For systems health management, the event T~E~ is defined by a set of performance
constraints that define the safe operating states of the system, based on x(k),
θ(k), and u(k). For a discharge cycle of the battery, the event of interest is
the end of the discharge of the battery (EOD), defined by when the battery state
of charge hits a voltage threshold V~EOD~. In this case, T~E~ is defined by V
&lt; V~EOD~, that is, when the battery voltage is less than the predefined
cutoff voltage, EOD is reached and T~E~ evaluates to 1. After the event is
triggered, a decision can be taken next for tasks to be performed based on the
health state of the system.

In the simulation, a model-based prognostics architecture is adopted and
implemented, in which there are two sequential problems: (i) the estimation
problem, which requires determining a joint state-parameter estimate based on
the history of observations up to time k, and (ii) the prediction problem,
which, at time k~p~, determines a probability distribution for the time
remaining until the end of discharge, ∆k~E~.

As shown in the prognostics architecture, Figure 4, at discrete time k, the
system is provided with inputs u~k~ voltage, current etc and provides measured
outputs y~k~. The estimation module uses this information, along with the
battery system model, to compute the joint-state parameter estimate
p(x(k),θ(k)|y(k~0~:k)). The prediction module uses the joint state-parameter
distribution and the system model, along with estimated future inputs, to
compute the probability distribution p(k~E~(k~P~)|y(k~0~:k~P~)) at given
prediction times k~P~. Full details of the model are available in
\[Daigle2013\].

<img src="media/prognostics_architecture.png" width="602" height="104" />

*Prognostics Architecture*


Appendix B
----------

### Precomputed Robotic Arm Force/Torque Tables

The force/torque lookup table is a .csv file. Columns 1 to 4 contain values of
parameters that influence the terrain dynamic response. Columns 5 to 7 provide
the force value in N, and 8 to 10 the torque in N·m, corresponding to the
specific values of those parameters. Column 1 includes values between 1 and 3,
which refer to the material type: it is equal to 1 if the bulk material is made
of ice fragments, 2 if the bulk material is snow, 3 if it is sand. In column 2,
the bite depth in m is specified. The table has four possible values of the bite
depth: 15 mm, 9 mm, 5 mm, 3 mm. Column 3 has integer values from 1 to 5 which
correspond to the pass number. Finally, column 4 contains the trenching distance
covered by the center of mass of the scoop since its first contact with terrain,
measured in m. While the material type and pass number are always integer
quantities, the bite depth and covered distance might have values different than
the ones specified in the lookup table. When current values of the bite depth
and covered distance do not coincide with the ones in the lookup table, the
plugin selects the row with the closest value.

Ice, snow and sand terrains are defined by their specific bulk material
parameters that dictate the particle-particle and particle-scoop interaction, as
well as the individual particle features. The value of these parameters,
reported in the following table, have been determined as a result of extensive
research and experimentation, and conveniently chosen to minimize computation
time.

|                                        | Snow                  | Ice fragments         | Sand                  |
|----------------------------------------|-----------------------|-----------------------|-----------------------|
| Material density                       | 300 kg/m^3^           | 900 kg/m^3^           | 1600 kg/m^3^          |
| Shear modulus                          | 1e+07 Pa              | 1e+07 Pa              | 1e+07 Pa              |
| Poisson ratio                          | 0.36                  | 0.36                  | 0.25                  |
| Particle-particle rolling friction     | 0.05                  | 0.05                  | 0.05                  |
| Particle-particle static friction      | 0.58                  | 0.58                  | 0.35                  |
| Particle-particle restitution coefficient | 0.88               | 0.88                  | 0.88                  |
| Particle-scoop rolling friction        | 0.05                  | 0.05                  | 0.04                  |
| Particle-scoop static friction         | 0.58                  | 0.58                  | 0.3                   |
| Particle-scoop restitution coefficient | 0.7                   | 0.7                   | 0.5                   |
| Cohesion                               | 0                     | 0                     | 0                     |
| Interaction model                      | Elastic, non-cohesive | Elastic, non-cohesive | Elastic, non-cohesive |
| Gravitational acceleration (magnitude) | 1.3 m/s^2^            | 1.3 m/s^2^            | 1.3 m/s^2^            |

Snow and sand particles are represented by single spheres with a 3.5 mm
diameter. Ice particles consist of a composition of four 3.5 mm diameter
spheres, to resemble a tetrahedral shape (see figure below).

<img src="media/particle_representation.png" width="300" />

The provided lookup table allows for a very accurate simulation of the
interaction between scoop and terrain when the given environment
characterization and scoop configuration.


Appendix C
----------

### PLEXIL Installation and Building

PLEXIL is hosted on sourceforge.net, which provides both source code and binary
distributions.  To avoid platform specific issues, it is best built from the
source code. This also has the added advantage of allowing customization of the
installation.

1.  Check out the source code:

> git clone https://git.code.sf.net/p/plexil/git plexil

2.  Install any of the following build prerequisites needed.  If you're not
    sure, try the build, see where it breaks, and install new packages as you
    go.  All of the following may be installed with sudo apt install
    &lt;package-name&gt;:

   -   make
   -   autotools-dev
   -   autoconf
   -   libtool
   -   g++
   -   ant
   -   gperf
   -   openjdk-8-jdk

3.  Add the following lines to your \~/.bashrc file, using your actual location
    of plexil in the first line.

```
export PLEXIL_HOME=/home/joe/plexil
export PATH=$PLEXIL_HOME/scripts:$PATH
source $PLEXIL_HOME/scripts/plexil-setup.sh
```

4.  Source your shell init file.

`source ~/.bashrc`

5.  Configure for the build as needed for OceanWATERS.

```
cd $PLEXIL_HOME
make src/configure
cd src
./configure CFLAGS="-g -O2" CXXFLAGS="-g -O2" --prefix=$PLEXIL_HOME
--disable-static --disable-viewer --enable-ipc
```

6.  Build PLEXIL.

```
cd $PLEXIL\_HOME
make
```

If you have problems, additional build information is available here: http://plexil.sourceforge.net/wiki/index.php/Installation.


Appendix D
----------

### Lander Command and Telemetry Dictionary

The following table lists the available lander operations and their associated
PLEXIL commands and ROS topics on which messages are published by the autonomy
module.

| **Component** | **Operation**   | **PLEXIL Command** | **ROS Action/Service**      | **ROS Topics**                           |
|---------------|-----------------|--------------------|-----------------------------|------------------------------------------|
| Antenna       | Pan             | pan\_antenna       | N/A                         | /ant\_pan\_position\_controller/command  |
| Antenna       | Tilt            | tilt\_antenna      | N/A                         | /ant\_tilt\_position\_controller/command |
| Arm           | Guarded Move    | guarded\_move      | ow\_lander::GuardedMove     | N/A                                      |
| Arm           | Linear Trench   | dig\_linear        | ow\_lander::DigLinear       | N/A                                      |
| Arm           | Circular Trench | dig\_circular      | ow\_lander::DigCircular     | N/A                                      |
| Arm           | Stow            | stow               | ow\_lander::stow            | N/A                                      |
| Arm           | Unstow          | unstow             | ow\_lander::unstow          | N/A                                      |
| Arm           | Grind           | grind              | ow\_lander::grind           | N/A                                      |
| Arm           | Deliver Sample  | deliver\_sample    | ow\_lander::deliver\_sample | N/A                                      |
| Camera        | Take Picture    | take\_picture      | N/A                         | /StereoCamera/left/image\_trigger        |

The following table lists the available lander telemetry and its associated
PLEXIL lookups and ROS topics on which messages are published by the simulator.

| **Component** | **Telemetry**                 | **PLEXIL Lookup**             | **ROS Topics**                         |
|---------------|-------------------------------|-------------------------------|----------------------------------------|
| Antenna       | Pan Angle <br> Pan Velocity   | PanDegrees <br> PanVelocity   | /ant_pan_position_controller/state joint_states                    |
| Antenna       | Tilt Angle <br> Tilt Velocity | TiltDegrees <br> TiltVelocity | /ant_tilt_position_controller/state/joint_states                          |
| Arm           | *joint \* property*<sup>1</sup> (cartesian product) | *Joint ++ Property*<sup>2</sup> (concatenation)   | /joint_states    |
| Camera        | Raw Image                | ImageReceived            | /StereoCamera/left/image\_raw          |

--------------------------------------------------------------------------------

1. joint = { *shoulder yaw, shoulder pitch, proximal pitch, distal pitch,
    hand yaw, scoop yaw, antenna pan, antenna tilt* }. property = { *position*,
    *velocity*, *effort* }.

2. Joints are ShoulderYaw, ShoulderPitch, ProximalPitch, Distal Pitch, Hand
    Yaw, Scoop Yaw, Antenna Pan, Antenna Tilt. Properties are Position,

--------------------------------------------------------------------------------

\[Daigle2013\] M. Daigle and C. Kulkarni, “Electrochemistry based Battery
Modeling for Prognostics”, Annual Conference of the Prognostics and Health
Management Society (PHM 2013), October 2013, New Orleans, LA.

