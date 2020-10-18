# Dependencies and configuration step

## libwebrtc

This project required a precompiled libwebrtc library which can be found and used using cmake "find_package" API. In other words, you need not only the pre-compiled library, public headers, definition, ..... but also a cmake script to help find_package find it.

You can either:
- use a cosmo "Community" libwebrtc package, which will be cosmo branded (included the media streams), and will allow you very quickly to validate that the project works as expected. This is what is used in the Continuous Integration scripts.
- compile libwebrtc yourself from the source (webrtc.org).

In that last case, in order to be compliant with find_package you can either prepare a libwebrtcConfig.cmake file, which should be located along the build artefacts, or a FindLibwebrtc.cmake module that you can keep in your repository. CoSMo packages directly provide their libwebrtcConfig.cmake, and [the following fork](https://github.com/SCG82/OBS-studio-webrtc) has a working example of a FindLibwebrtc.cmake with a manual build of webrtc.

## Others

You can use the libobs' pre-compiled dependencies (recommended if you want to use the packaging later), or install each dependence yourself (only if you really know what you're doing, this is really brittle).
* windows: OBS studio win64 dependencies can be downloaded [here](https://obsproject.com/downloads/dependencies2017.zip)
* Qt5 5.9 or newer
  * Windows: using the Qt5 community installer works just fine
  * Mac: using the Qt5 community installer is still not fully supported by OBS. Untill we fix that, the easiest way is to stay close to OBS' continuous integration scripts for now, e.g. use homebrew.
* CMake 3.12 or newer (obs only needs 2.8)

Follow these [instructions to configure and build OBS-webrtc](https://github.com/obsproject/obs-studio/wiki/Install-Instructions#windows-build-directions).

# getting the source code

* Clone the repository and **submodules**:

         git clone --recursive https://github.com/obsproject/obs-studio.git

* If you do not know what submodules are, or you are not using git from the command line, **PLEASE make sure to fetch the submodules too**.