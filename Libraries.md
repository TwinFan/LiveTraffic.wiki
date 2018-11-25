# libz / zlib

Could be downloaded from: https://zlib.net/zlib_license.html

Not actually built individually, comes with OS and/or with libpng.

# CURL

Download latest Source Archive from https://curl.haxx.se/download.html

## Windows

Used Visual Studio to open `projects\Windows\VC15\lib\libcurl.sln`.

Built the solution for targets
- `LIB Debug - DLL Windows SSPI / x64`: `build\Win64\VC15\LIB Debug - DLL Windows SSPI\libcurld.lib`
- `LIB Release - DLL Windows SSPI / x64`: `build\Win64\VC15\LIB Release - DLL Windows SSPI\libcurl.lib`

## Mac OS

Build using the script MacOSX-Framework64Lib provided here in the docs folder,
which creates a 64 Bit static library.

# libpng

Download latest Source code from http://www.libpng.org/pub/png/libpng.html

## Windows

Used Visual Studio to open `projects\vstudio\vstudio.sln`.

Built the projects `zlib` and `libpng` for targets
- `Debug Library / x64`: `projects\vstudio\x64\Debug Library\libpng64.lib` and `zlib.lib`
- `Release Library / x64`: `projects\vstudio\x64\Release Library\libpng64.lib` and `zlib.lib`

## Mac OS

Used the provided `projects/xcode/libpng.xcodeproj`,
changed from shared to static library.

# xplanemp

Created my own fork at https://github.com/TwinFan/libxplanemp, which includes
- processing of `VERT_OFFSET` commands in `xsb_aircraft.txt`
- changes to reduce warnings
- a `CMakeSettings.json` file and changes to `CMakeLists.txt` to help the Visual Studio CMake system

Had to download `GL/glext.h` and `KHR/khrplatform.h` from

- https://github.com/KhronosGroup/OpenGL-Registry/tree/master/api/GL
- https://github.com/KhronosGroup/EGL-Registry/tree/master/api/KHR

and provided it in central include directories

## Windows

Used Visual Studio to open the folder `libxplanemp` and used the CMake build system.
Defined following variables in `CMakeSettings.json`:

- `XPSDK_DIR` to point to the XPLM SDK
- `ADDITIONAL_INCLUDES` (new with my fork) to point to additional include directories, in my case to where `libpng`, `GL`, `KHR` includes are located.

Built the targets
- `x64-Debug`: `build\x64-Debug\xplanemp.lib`
- `x64-Release`: `build\x64-Release\xplanemp.lib`

## Mac OS

Provided an [XCode project](https://github.com/TwinFan/libxplanemp/tree/master/xplanemp.xcodeproj) in the main folder.

# X-Plane API

Download latest version from https://developer.x-plane.com/sdk/plugin-sdk-downloads/

# parson

Download latest version https://github.com/kgabis/parson

Copy the 2 files `parson.c` and `parson.h` into the project.
It is compiled as part of LiveTraffic, not separately.