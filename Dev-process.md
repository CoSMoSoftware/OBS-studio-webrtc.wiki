* Clone the repository and **submodules**:

         git clone --recursive https://github.com/obsproject/obs-studio.git

* If you do not know what submodules are, or you are not using git from the command line, **PLEASE make sure to fetch the submodules too**.

# macOS Directions

## Build / Compile

* Install FFmpeg, x264, Qt5, and cmake (e.g. using macports or homebrew).

* Make sure to have the OSX 10.9 or newer SDK installed (comes with recent versions of Xcode)

* In a terminal, go to the obs-studio directory create a 'build' sub directory and change to it, then to build, type:

        cmake .. && make

## runtime dependencies

        sudo python ../CI/install/osx/build_app.py --base-dir rundir/RelWithDebInfo/ 

### Before any UI gets up

* It builds in a modular structure by default.  To run it via terminal, type "open OBS.app", if it fails, go into OBS.app/Contents/Ressources/bin/ to get the obs binary

* NOTE: If you are running via command prompt, you *must* be in the 'bin' directory specified above, otherwise it will not be able to find its files relative to the binary.

* you will be likely getting a lot of missing dynamic libs, especially Qt Framework and WebRTC framework. Make a symbolic link to the local folder (/bin):

        ln -s ~/Qt5.12.1/5.12.1/clang_64/lib/QtCore.framework QtCore.framework

### After any UI gets up

* you have solved all the critical dependencies, but the plugin are dynamically loaded. Check in the terminal for error messages like:

        error: os_dlopen(../obs-plugins/obs-outputs.so->../obs-plugins/obs-outputs.so): dlopen(../obs-plugins/obs-outputs.so, 1): Library not loaded: @rpath/WebRTC.framework/WebRTC

you can solve them with some more symbolic links.

## package and release

* To create an app bundle instead, do NOT use the command: `make package`. This would create a .dmg file with an app bundle inside, however this package will be unusable on any other computer than the one it was built on.

* check that all the relative paths are generic:

          otool -L  _CPack_Packages/Darwin/Bundle/obs-studio-x64-2.8-3-modified/OBS.app/Contents/Resources/bin/obs

* do not forget to validate the package on a different (clean, factory reset) computer before making it available.