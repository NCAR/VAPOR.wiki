Ensure the following:
1) In the root of your vapor repository open CMakeLists.txt.  Ensure the build-doxygen option is ON.
_option (BUILD_DOC "Build Vapor Doxygen documentation" ON)_

2) In your build directory, open CMakeCache.txt.  Ensure that the BUILD_DOC option is ON
_BUILD_DOC:BOOL=ON_

3) In your build directory, issue the _make doc_ command.