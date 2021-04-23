Caveats and Known Issues in this Release
----------------------------------------
# ow_simulator

## Runtime issues

### rqt

When the simulator is started the arm services (`/arm/*`) are sometimes not in the Service Caller menu.  Refresh the list to see them.

### Errors and warnings

The following errors and warnings sometimes occur when the simulator is starting.  They may be safely ignored if they just occur a few times.
```
[ERROR] [1615934813.654174508, 1916524802.002500057]: CelestialBodyPlugin::OnUpdate - "sun" passed to lookupTransform argument source_frame does not exist.
[ERROR] [1615934813.654249084, 1916524802.002500057]: CelestialBodyPlugin::OnUpdate - "jupiter" passed to lookupTransform argument source_frame does not exist.
[ WARN]: Skipping virtual joint 'fixed_base' because its child frame 'base_link' does not match the URDF frame 'world'
```

## Build issues

### irg_open

When first built, the following warning occurs.  It can be safely ignored, and if desired, suppressed with `catkin build --cmake-args -Wno-dev`.

```
CMake Warning (dev) at /usr/share/cmake-3.10/Modules/FindBoost.cmake:911 (if):
Policy CMP0054 is not set: Only interpret if() arguments as variables or
keywords when unquoted. Run "cmake --help-policy CMP0054" for policy
details. Use the cmake_policy command to set the policy and suppress this
warning.

Quoted variables like "chrono" will no longer be dereferenced when the
policy is set to NEW. Since the policy is not set the OLD behavior will be
used.
Call Stack (most recent call first):
/usr/share/cmake-3.10/Modules/FindBoost.cmake:1558 (_Boost_MISSING_DEPENDENCIES)
/usr/share/OGRE/cmake/modules/FindOGRE.cmake:318 (find_package)
/usr/lib/x86_64-linux-gnu/cmake/gazebo/gazebo-config.cmake:175 (find_package)
CMakeLists.txt:14 (find_package)
This warning is for project developers. Use -Wno-dev to suppress it.
```