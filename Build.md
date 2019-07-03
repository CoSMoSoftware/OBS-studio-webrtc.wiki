# Dependencies

## libwebrtc

This project required a precompiled libwebrtc library which can be found and used using cmake "find_package" API. In other words, you need not only the pre-compiled library, public headers, definition, ..... but also a cmake script to help find_package find it.

You can either:
- use a cosmo "Community" libwebrtc package, which will be cosmo branded (included the media streams), and will allow you very quickly to validate that the project works as expected. This is what is used in the Continuous Integration scripts.
- use a commercial cosmo libwebrtc package (strongly suggested for production, and to gain time). This is what is used in the main professional builds. It does not contain anything else than what is in the open source libwebrtc, it's a convenience package (for GPL compliance).
- compile libwebrtc yourself from the source.

In that last case, in order to be compliant with find_package you can either prepare a libwebrtcConfig.cmake file, which should be located along the build artefacts, or a FindLibwebrtc.cmake module that you can keep in your repository. CoSMo packages directly provide their libwebrtcConfig.cmake, and [the following fork](https://github.com/SCG82/OBS-studio-webrtc) has a working example of a FindLibwebrtc.cmake with a manual build of webrtc.

What you do NOT want is to hardcode libwebrtc support in your project.t

## Qt5

## OpenSSL

## CMake

# compilers and build toolchains

# getting the source code

* Clone the repository and **submodules**:

         git clone --recursive https://github.com/obsproject/obs-studio.git

* If you do not know what submodules are, or you are not using git from the command line, **PLEASE make sure to fetch the submodules too**.

# local build

* Windows
* MacOS
  * Install FFmpeg, x264, Qt5, and cmake (e.g. using macports or homebrew).
  * Make sure to have the OSX 10.9 or newer SDK installed (comes with recent versions of Xcode)
  * In a terminal, go to the obs-studio directory create a 'build' sub directory and change to it, then to build, type:

        makedir build && cd build
        cmake .. && make


