In OceanWATERS, lander/environment interaction is limited to the arm's
end effectors interacting with the terrain.  At present the lander legs are
anchored to the ground and there is no force feedback during arm operations.

NOTE: The LinkForcePlugin and associated lookup tables described in the following paragraphs are implemented in the code but are not integrated or available for use in the current release of OceanWATERS.

The scoop/terrain interaction is characterized in terms of dynamic feedback on
the scoop during the sample collection. Dynamic feedback is implemented by the
LinkForcePlugin, which is a Gazebo plugin that provides force and torque
resulting from the scooping operation as the scoop moves through granular
material produced by the grinding operation. The torque vector is calculated
with respect to the center of mass. The force and torque vectors are applied to
the center of mass of the scoop. The LinkForcePlugin subscribes to a ROS topic
published by the autonomy node to receive information about: material type, the
scoop targeted bite depth and pass number. The exact meaning of these parameters
will be explained in the following section.

The LinkForcePlugin reads a lookup table, which contains numerical data on force
and torque applied to the scoop during a trenching motion through granular
material simulated using a Discrete Element Method (DEM) model. DEM modeling has
been chosen to provide terrain feedback because it takes into account the
specific end effector geometry, granular material properties and the
environmental conditions, providing a more realistic and customizable force
feedback characterization. DEM software is based on the modeling of physical
interactions at a particle level, taking into account elastic forces, normal and
rolling friction, plastic deformation of the particles and cohesion. The lookup
table currently implemented in OceanWATERS was generated through extensive
simulations performed using the commercial DEM software EDEM.

Future releases of OceanWATERS may allow the user to implement customized
terrain interaction feedback for any end-effector configuration, particle shape,
bulk material properties, sample collection procedure.  For example, this may be achieved by
incorporating the open source DEM software Yade in the OceanWATERS simulation.  See below for further details.

### Precomputed Robotic Arm Force/Torque Tables

The lookup table contains force and torque data acting on the scoop during its
interaction with the terrain, resulting from DEM simulations. For these
simulations, a simplified version of the scoop design from the Phoenix Mars
Lander has been adopted (see picture below).

<img src="media/scoop.png"/>

A sample collection strategy, suitable for Europa-like surface terrains, has
been developed and used in the DEM simulations. The sample collection strategy
consists of a sequence of five passes of the scoop through the same terrain
region, digging deeper with each pass. Each pass is also called a bite. When one
pass is over, the scoop deposits its collected material in a safe dumping zone
away from the trench, and the next pass starts. Between two consecutive bites,
the excavated depth increases a fixed quantity, referred to as bite depth.
During a single pass, the scoop follows a circular motion with a rotational
velocity of 30 deg/s. See [Appendix B](Appendices.md) and \[Catanoso2020\] for additional
details.

### Run-time Force/Torque Computation (Potential future feature)

Computation of force and torque resulting from a custom terrain interaction
scenario may be supported in OceanWATERS at a later software release. This
planned feature would allow users to specify:

-   Material properties of the scooped terrain, such as: density, internal
    friction, cohesion, and elastic properties.

-   End effector properties, such as: shape, mass, trajectory, and the friction
    coefficient with the terrain.

-   Simulation parameters typical of DEM, such as: particle size and time step
    interval.

This may be accomplished by integrating the open source DEM software Yade into
OceanWATERS.

Users interested in this potential feature should be aware that computations of
this nature are much slower than real-time. Depending on the material and end
effector properties and the simulation parameters selected, a custom terrain
interaction scenario can take up to 20 hours or more to process on a modern
laptop or workstation. Users interested in eventually incorporating this potential
feature into their studies should carefully consider how long each simulation
run will take and schedule accordingly.

The Yade integration would use a custom Cosimulation Gazebo plugin for ROS. The plugin allows the user to initially either select from preset terrain profiles, such as: snow, sand, and ice, which have been used and tested in development, or to provide characterization parameters for a custom terrain. As previously mentioned, the user-specified parameters may include material properties, end effector properties, and/or YADE simulation parameters. Additionally, the user may specify where raw force and torque feedback output files are generated. This provides the user with high levels of flexibility in catering the simulation to a specific use case.

The parameters would be utilized to create a wrapper for the use case that interacts with the Yade API to generate a simulation. The terrain interaction scenario would be completed by Yade and the output files found in the directory specified by the user. The output files are also parsable by the Cosimulation plugin to scan for potential system failure based on preset tolerances. The plugin can inform the user of when and where failure might be expected based on the simulation results. 


--------------------------------------------------------------------------------

\[Catanoso2020\] Catanoso, D., Stucky, T., Case, J., and Rogg, A., “Analysis of
Sample Acquisition Dynamics Using Discrete Element Method”. IEEE Aerospace
Conference, Yellowstone Conference Center, Big Sky, Montana, USA, March 7-14,
2020.

