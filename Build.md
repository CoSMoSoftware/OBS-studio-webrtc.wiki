# Dependencies and configuration step

## libwebrtc

This project required a precompiled libwebrtc library which can be found and used using cmake "find_package" API. In other words, you need not only the pre-compiled library, public headers, definition, ..... but also a cmake script to help find_package find it.

You can either:
- use a cosmo "Community" libwebrtc package, which will be cosmo branded (included the media streams), and will allow you very quickly to validate that the project works as expected. This is what is used in the Continuous Integration scripts.
- use a commercial cosmo libwebrtc package (strongly suggested for production, and to gain time). This is what is used in the main professional builds. It does not contain anything else than what is in the open source libwebrtc, it's a convenience package (for GPL compliance).
- compile libwebrtc yourself from the source.

In that last case, in order to be compliant with find_package you can either prepare a libwebrtcConfig.cmake file, which should be located along the build artefacts, or a FindLibwebrtc.cmake module that you can keep in your repository. CoSMo packages directly provide their libwebrtcConfig.cmake, and [the following fork](https://github.com/SCG82/OBS-studio-webrtc) has a working example of a FindLibwebrtc.cmake with a manual build of webrtc.

What you do NOT want is to hardcode libwebrtc support in your project. Do NOT define includes, definitions, source file, libraries and so on in your main project. If you cannot deal with the cmake find_package interface, at least write everything regarding locating libwebrtc, and extracting what you need in variables, in a separate file, and then use those variables in the main code, to isolate it from variation in libwebrtc.

libwebrtc is compiled the official way. On windows it means LLVM compilaer (clang) was used, but the standard libraries and the linker come from MSVC. At the time of writing, MSVC 2017 is needed.

## Others

You can use the libobs' pre-compiled dependencies (recommended if you want to use the packaging later), or install each dependence yourself (only if you really know what you're doing, this is really brittle).
* windows: OBS studio win64 dependencies can be downloaded [here](https://obsproject.com/downloads/dependencies2017.zip)
* Qt5 5.9 or newer
  * Windows: using the Qt5 community installer works just fine
  * Mac: using the Qt5 community installer is still not fully supported by OBS. Untill we fix that, the easiest way is to stay close to OBS' continuous integration scripts for now, e.g. use homebrew.
* CMake 3.12 or newer (obs only needs 2.8)

There is still a dependency on OpenSSL for the signalling transport protocol (websocket). This will be addressed and sync'ed with OBS SSL libraries after the port to 23.
* dependency for the websocket client plugin: [OpenSSl 1.1.0](https://mirror.firedaemon.com/index.php?dir=OpenSSL%2F)

Follow these [instructions to configure and build OBS-webrtc](https://github.com/obsproject/obs-studio/wiki/Install-Instructions#windows-build-directions).

**Important** : When setting variables in the CMake-gui, add this variable : 
 * `OPENSSL_ROOT_DIR` (path to OpenSSL downloaded with the link above)
   * if openssl-1.1.1c the path is `openssl-1.1.1c-dev/openssl-1.1/x64`
   * if openssl-1.1.0k :
     * First, move the folder `include/` into `x64/`
     * Then set the path to `openssl-1.1.0k-dev/openssl-1.1/x64`

# compilers and build toolchains
We used the same build environment as libwebrtc 69 (MSVC 15 2017 community)

# getting the source code

* Clone the repository and **submodules**:

         git clone --recursive https://github.com/obsproject/obs-studio.git

* If you do not know what submodules are, or you are not using git from the command line, **PLEASE make sure to fetch the submodules too**.

# local build

* Windows
  * Scripting needs to be disabled for now (see the corresponding command line flag below)
  * You might experience discrepancy in JANSON library setting if you compile it yourself. /MD and /MT flags are being wrongly switch somewhere, and we are working on fixing this.
  * in an (msvc 2017 x64 native) CMD prompt run:

        makedir build && cd build
        cmake ^
          -G "Visual Studio 15 2017 Win64" ^
          -DENABLE_SCRIPTING=OFF ^
          -DCOPIED_DEPENDENCIES=false ^
          -DCOPY_DEPENDENCIES=true ^
          -DBUILD_CAPTIONS=false ^
          -DCOMPILE_D3D12_HOOK=true ^
          -DBUILD_BROWSER=false ^
          -DQt5_DIR=%qt5Path% ^
          -Dlibwebrtc_DIR=%libwebrtcPath% ^
          -DOPENSSL_ROOT_DIR=%opensslPath% ^
          ..
        cmake --build . --config Release

* MacOS
  * Install FFmpeg, x264, Qt5, and cmake (using macports or homebrew).
  * Make sure to have the OSX 10.9 or newer SDK installed (comes with recent versions of Xcode)
  * In a terminal, go to the obs-studio directory create a 'build' sub directory and change to it, then to build, type:

        makedir build && cd build
        cmake .. && make
