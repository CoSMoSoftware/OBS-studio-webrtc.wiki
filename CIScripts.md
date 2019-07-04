# Status in OBS 21

Don't get me started on OBS build, package, CI scripts. With time we will rewrite them toward modern cmake but for now, it is the way it is.

- The project contains several local versions of FindXXXX modules that do not use modern cmake (target-based), but old variable-based CMake, with specific syntax, to enable their multi-architecture builds and packaging.
- some variables are passed through environment, or command line, or both, but never in the standard way nor would it use the config files shipped with external projects (Qt).
- the versions of some packages are expected, and hardcoded in the CI scripts, but no versioning is used in the local modules, and thus, nor in the find_package API.
- the result of the build is NOT ALWAYS an usable executable. One need to go fetch some CI scripts to make them usable.
- cpack is almost never used for packaging. Actually you need to do a separate cmake run for packaging.
- I would be afraid to compute coverage given that there is no test by default.

# In our builds

## automated build and build-bots

in the m73-port branch, we make something simpler, aiming for deterministic, automatic build, if possible self contained in CMake.

It would take time to move all the rebuild dependencies to External projects, even though it would be the right thing to do to sync settings and enable more build types, so we did not do that.

We reused the appveyor and travis scripts, and extended them to use libwebrtc and openssl 1.1 the two new dependencies. libwebrtc is provided not as a package, but as a zipped install_tree, like the other dependencies. It is provided as a community build, i.e. no extra args (and most noticeably no support for H.264), and a cosmo logo watermark on the top left hand corner of all videos. We had to automate the download from Google Drive.

We added support for CDash submission in the repository and made sure that the direct build commands were changed to Experimental build command to send the result to a public dashboard:
https://my.cdash.org/index.php?project=OBS-Studio-WebRTC

We also run CPack for windows, which should be OK.

## know limits or issues as of july 4

- The build in RelWithDebInfo does not work because of a limit in the UseLibwebrtc.cmake script which does not pass the /MT flag to the compiler of the dependent project in that configuration. The CI builds are Release builds and should not exhibit this problem. Waiting for an updated libwebrtc package, the work around is to manually go change the runtime library settings, in the obs-output project => C/C++ => code generation.
- There is no upload of any artefact.
