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

OceanWATERS models the appearance of the celestial sphere. The apparent position
of Jupiter, and the Sun as a function of time are represented in the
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

Terrain is currently assumed to be a homogeneous icy material that can be ground
up by our lander's grinder tool. There is no visual feedback when
terrain is ground into ice tailings, which is an area for future improvement.
The grinder will, however, form a trench in the simulation's collision model
allowing the scoop to follow where the grinder has been. The scoop will have a
more obvious effect on the visuals and show where ice tailings have been removed.


# Example Worlds

The software comes with a synthesized set of Gazebo worlds that the simulator can be run against:
* atacama_y1a.world: This world currently provides the best approximation to the landing site for for the europa mission
* terminator.world: A world file with terrain and surface aspects that matches lunar environment
* terminator_workspace.world: Same environment as terminator.world but with a flat slightly tilted workspace
* test_dem.world: Same environment as terminator.world but with a different landscape.

These example worlds are located within the [ow_europa](https://github.com/nasa/ow_europa) repository.  Conveniently, a set of matching launch files are provided that launch the simulator along with the Europa Lander properly positioned:
* atacama_y1a.launch
* europa_terminator.launch
* europa_terminator_workspace.launch
* europa_test_dem.launch

The launch files are part of the ow_simulator/ow package.