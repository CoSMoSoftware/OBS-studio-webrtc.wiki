Here is the list of all usual modifications one would want to do to "white label" this project.
Each item will eventually have a page or a ticket for reference.

# Main UI -  App look and feel
1. Change the main name in the top left corner to XXX
1. In the help menu
   1. remove Help Portal
   1. remove Join Discord Server
   1. remove Check For Update
1. Change Visit Website link to https://www.XXX.com/
1. Change About OBS menu
   1. to About XXX
   1. replace logo
   1. strip content away apart from 64 Bit
   1. Add "XXX Studio is for live single and multi camera film shoot streaming ..."
1. Change Quit OBS menu to Quit XXX
1. Turn off the auto update feature
1. Make the default service Millicast
```
   UI/window-basic-settings-stream.cpp
```
1. Under Preferences>Service remove all Services apart from <Millicast> and rename it XXX.
```
  plugins/rtmp-services/webrtc-millicast.c:	return "Millicast WebRTC Streaming Platform";
```
1. Update title bar:
```
  UI/window-basic-main.cpp 
```

# On-Disk Features
1. Change name of Application support folder, logs and crash reports to XXX

# Packaging
1. For the version, add 1.0.1
1. Change the Mac system Tray icons (Top right) to XXX icons. .icns file to be supplied
1. Replace App icon with XXX logo
1. Replace App name with XXX
```
  UI/CMakeLists.txt:	set( _gui_name XXX )
```
1. Rename installer package to xxx-<mac|win>-<version>.<dmg|xxx>
1. In installer pages change logo and replace all instances of OBS with XXX
```
  UI/data/locale/en-US.ini 
```