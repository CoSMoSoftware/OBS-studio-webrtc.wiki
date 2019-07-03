# Local Install and Test

## MacOS

### runtime dependencies

        sudo python ../CI/install/osx/build_app.py --base-dir rundir/<CMAKE_BUILD_TYPE>/ 

### Before any UI gets up

* It builds in a modular structure by default.  To run it via terminal, type "open OBS.app", if it fails, go into OBS.app/Contents/Ressources/bin/ to get the obs binary

* NOTE: If you are running via command prompt, you *must* be in the 'bin' directory specified above, otherwise it will not be able to find the files as all the path are relative to the binary location.

* you will be likely getting a lot of missing dynamic libs, especially Qt Framework and WebRTC framework. One workaround to be able to test locally for now without creating a full package is to make symbolic links to the missing files or frameworks in the local folder (/bin):

        ln -s ~/Qt5.12.1/5.12.1/clang_64/lib/QtCore.framework QtCore.framework

### After any UI gets up

* you have solved all the critical dependencies, but the plugin are dynamically loaded using dl_open. It means it is very possible that a plugin was NOT loaded, but the UI is still functional. If abs-output is not loaded, then OBS will only fail when you will try streaming. Check in the terminal for error messages like:

        error: os_dlopen(../obs-plugins/obs-outputs.so->../obs-plugins/obs-outputs.so): dlopen(../obs-plugins/obs-outputs.so, 1): Library not loaded: @rpath/WebRTC.framework/WebRTC

you can solve them with some more symbolic links (WebRTC framework).

## Windows

### Runtime

You cannot see the plugin loading problems in the terminal anymore, so go in the GUI help->logs->current logs to check if everything went well.

You will likely have the same problem as the mac build: namely dll missing before and after the UI gets up:

* you will be likely getting a lot of missing dynamic libs, especially Qt Framework and WebRTC framework.
* you likely will have to manually copy libssl, libcrypto and libcurl into the obs-plugin dir for now.
* the plugins might not be found or loaded, and it likely means there is a dependency problem. Check using dependency walker (here)[http://www.dependencywalker.com] until you find the missing one and copy it over.