Table of Contents
=================

* [Celestial Sphere Appearance](#celestial-sphere-appearance)
  * [Planetary Ephemerides](#planetary-ephemerides)
  * [Planetary Ephemeris Node](#planetary-ephemeris-node)
* [Illumination](#illumination)
  * [Direct Illumination](#direct-illumination)
  * [Indirect Illumination](#indirect-illumination)
* [Surface Properties](#surface-properties)
* [Example Worlds](#example-worlds)

# Celestial Sphere Appearance

OceanWATERS models the appearance of the celestial sphere. The apparent
position of Jupiter, and the Sun as a function of time are represented in the
environment, taking into account lightspeed delays.

## Planetary Ephemerides

To determine the location of celestial objects OceanWATERS utilizes the SPICE
Toolkit, ephemerides and software developed by [NASA JPL’s Navigation and
Ancillary Information Facility (NAIF)](https://naif.jpl.nasa.gov/naif). For a
given observer location and time, SPICE determines the position, velocity, and
orientation of a given target body relative to the observer. These capabilities
are also utilized for illumination and shadow modeling.

### Planetary Ephemeris Node

Support for determination of the positions of the sun and planetary bodies is
implemented in the irg\_planetary\_ephemeris ROS node. A configuration file and
ephemerides for the node can be found in the config and data sub-directories,
respectively, of the ow\_ephemeris package.

# Illumination

Gazebo is used to simulate illumination conditions in OceanWATERS. The
simulation has three light sources:

-   Direct light from the sun, implemented as a directional light and casting
    shadows with OGRE's implementation of Parallel Split Shadow Maps (PSSM).
-   Indirect light from celestial bodies (such as Jupiter, Saturn, and stars)
    and sunlight reflected off terrain. Indirect light does not cast shadows
    as it is difficult to implement accurate shadows from area light sources
    with real-time graphics.
-   Lander lights, implemented as typical OpenGL spotlights plus projected
    textures. The textures simulate the non-uniform nature of lensing on the
    lights. These lights do not cast shadows because, being close to the
    cameras, their shadows would have little impact on the final camera
    images. Since these lights are effectively point sources, quality shadows
    could be added.

We use physical units of [lux](https://en.wikipedia.org/wiki/Lux), or luminous
flux per unit area, as our light
“intensity” values. To simulate light outside the visual spectrum, physical
units of Watts per unit area would be more appropriate.

## Direct Illumination

Direct illumination modeling is implemented in custom [GLSL](https://www.khronos.org/opengl/wiki/Core_Language_(GLSL)) shader code.
Because the sun is very far away it can be implemented as a directional light,
which maps well to a single shader [uniform variable](https://www.khronos.org/opengl/wiki/Uniform_(GLSL)) called sunIntensity.
The sunIntensity value is computed based on each mission site’s distance from
the sun. Lander lights are modeled as “spotlights,” in computer graphics
parlance. Lander lights are defined such that their cast light intensity at one
meter is 1000 lux and attenuates with distance.

## Indirect Illumination

Sunlight reflected from large bodies, such as Jupiter and terrain at a mission
site, and starlight, which is effectively emitted by the whole sky, is more
difficult to simulate with real-time computer graphics than directional or point
lights. Our solution is to render the environment into an
[irradiance environment map](https://learnopengl.com/PBR/IBL/Diffuse-irradiance)
and use it as another light source. An irradiance environment map is
essentially a blurred view of the environment stored in a cubemap. Retrieving a
value from the cubemap using a surface normal provides all the light that would
be scattered by that point on the surface if it were a perfect Lambertian
reflector. This technique is limited in that it does not simulate specular
reflections or shadows.

The point-of-view of our cubemap is just above the lander, near the lander
camera. Since we have already chosen realistic light intensities and surface
albedos, the values baked into this texture are an accurate representation of
reflected light. We render everything in the scene except the sun and lander to
create the irradiance environment map. The sun is a direct light source
simulated separately, and the lander has large moving parts which would cause
unrealistic changes in lighting when moved.

# Surface Properties

For the purpose of poking, digging, and grinding; the terrain is assumed to
be a homogeneous icy material that can be processed into tailings by the grinder
end-effector. When a grind is deep enough, terrain will be flattened and its
appearance in that region will be altered to look like snow.

<img src="media/grinded_terrain.jpg" width="300px"/>
**Figure 1**. *A segment of terrain that has been processed by the grinder and
is now flat and snowy. Note that some surrounding terrain appears to be
untouched; however, this is not the case. The change in terrain height must be
enough for it to change appearance like this. Some terrain may be processed, but
may not appear so.*

The action of the grinder on the terrain is simulated by modifying the terrain's
invisible collision model, which allows the scoop to pass through terrain only
where the grinder has operated on. The action of the scoop on the terrain has a
more visible effect as it modifies the terrain's visual model, digging a trench
as it passes through.

## Material Distribution

The ability to simulate disparate materials in the surface and subsurface is
available through the **MaterialDistributionPlugin** located in the
**ow_materials** package. This plugin is capable of superimposing a 3D
axis-aligned grid of voxels over the existing terrain model. Each voxel within
the grid contains of blend of materials that are automatically synthesized from
the terrain texture based on reference colors that can be selected by the user.
**Figure 2** shows how this material grid looks for atacama_y1a with 3 different
materials represented.

<img src="media/material_grid.png" width="300px"/>
**Figure 2**. *Material grid constructed in atacama_y1a. Blue represents water
ice, green is salt, and red is Mg hydrates.*

Materials are defined by the user as a yaml file that gets loaded as ROS
Parameters during simulation start-up. The default file is located at
`ow_materials/config/materials.yaml`. To change available materials either this
file can be modified, or the file attribute of the load command can be changed
in `ow/launch/common.launch`.

The following is a valid definition of a material taken from the
`materials.yaml` file.

```yaml
ICE:
  density: 997 # kg/m^3
  visualize_color: {r: 0, g: 0, b: 255}
```

Physically, materials at present only vary by their density. This means there
will be no difference in digging or grinder power consumption for operating
on different materials; however, regolith particle weights will vary based on
their composition.

### Material Visualization

The `visualize_color` is to help more clearly differentiate materials in the
Rviz visualizations. When Rviz is launched, two material grid Display options
are available, but are initially unticked, they are: *material_grid* and
*dug_points*.

The *material_grid* visualization shows the entirety of the grid
as many cubes. The color of each cube is based on an interpolation between the
`visualize_color` values of its constituent materials weighted by their relative
concentrations in that cube. So if your **ice** material is visualized by blue,
your **salt** material is visualized by green, and there is a voxel containing
about 50% **ice** and 50% **salt**, the cube representing that voxel in this
visualization will be colored yellow. An example of the *material_grid*
visualization can be seen in **Figure 2**.

The *dug_points* visualization will display cubes, representing voxels, that
have been intersected by the path of either the grinder or scoop during a dig
operation. Cubes will disappear after 60 seconds of simulation time; however,
pausing the simulation will pause this countdown. The color of the cubes
displayed in *dug_points* will is interpolated from the blended result of all
of the voxel contents intersected within that particular modification frame. So
if the scoop passes through an area of terrain with a high concentration of a
material with a red `visualize_color`, you can expect the `dug_points`
cubes to shift to red within that area. **Figure 3** shows an example of the
visualization.

<img src="media/dug_points.png" width="300px"/>
**Figure 3**. The *dug_points* display in Rviz following a **TaskScoopLinear**
operation. The shape of this clustering of cubes will roughly match the shape of
newly dug trench. A grind operation will produce a similar clustering of cubes
when this display is ticked.

### Grid Generation

```xml
<plugin name="materials_distribution_plugin" filename="libMaterialDistributionPlugin.so">
  <corner_a>0  -1   0.3</corner_a>
  <corner_b>1.3 1   0.0</corner_b>
  <cell_side_length>0.007</cell_side_length>
  <materials>
    <reference_color material="ICE">         255 255 255  </reference_color>
    <reference_color material="SALT">        185 170 189  </reference_color>
    <reference_color material="MG_HYDRATES"> 100  95  90  </reference_color>
  </materials>
</plugin>
```

Since the MaterialDistributionPlugin is a Gazebo model plugin, this plugin
element must go inside of the `<model>` element for the world's terrain. The
vector values of **corner_a** and **corner_b** are opposite corner positions
of an axis-aligned box that intersects the terrain. These corner positions are
relative to the terrain's position and are in meters. The **cell_side_length**
is defines the side length of a voxel cube, and is in meters.

Each voxel contains a blend of the materials represented as fractions of the
whole voxel volume. At simulation start-up time, these concentrations are
computed based on
1. what materials are defined in `materials.yaml`, and
2. the closeness of a material's reference color to the pixel value directly
above it on in the terrain's abledo texture. A more detailed explanation of how
this is done is available in [Appendix D](
https://github.com/nasa/ow_simulator/wiki/Appendices#appendix-d---).

To generate a grid, materials defined in `materials.yaml` must be mapped by name
to reference colors in a given world's `model.sdf` file. An example of this can
be seen in [the atacama_y1a's `model.sdf` file](
https://github.com/nasa/ow_europa/blob/master/models/atacama_y1a/model.sdf).


#### Notes on Performance
The values selected for atacama_y1a's material grid were optimized for performance material precision. Adjust

Smaller voxels results in lower performance during dig operations. Specifically,
the density of voxels in the grid scales cubic with **cell_side_length**. This
means relatively small increases in the value can result in huge performance
loss during dig operations.

On the other hand, the size of the axis-aligned box, determined by values of
**corner_a** and **corner_b**, will primarily impact memory usage during
runtime. It is therefore recommended to only define the material grid within
the workspace of the lander's robotic arm so to keep memory usage only as large
as it needs to be.



### Regolith Material
TODO


# Example Worlds

The software comes with a synthesized set of Gazebo worlds that the simulator
can be run against:
* atacama_y1a.world: This world currently provides the best approximation to the landing site for for the europa mission
* terminator.world: A world file with terrain and surface aspects that matches lunar environment
* terminator_workspace.world: Same environment as terminator.world but with a flat slightly tilted workspace
* test_dem.world: Same environment as terminator.world but with a different landscape.

These example worlds are located within the [ow_europa](https://github.com/nasa/ow_europa)
repository.  Conveniently, a set of matching launch files are provided that
launch the simulator along with the Europa Lander properly positioned:
* atacama_y1a.launch
* europa_terminator.launch
* europa_terminator_workspace.launch
* europa_test_dem.launch

The launch files are part of the ow_simulator/ow package.
