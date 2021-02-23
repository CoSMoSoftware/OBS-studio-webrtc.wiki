# Main Window Buttons
![OBS Main Window Buttons](http://ludo17.free.fr/obs/main_window_buttons.png)

Buttons "Start Streaming" and "Start Recording" are not accessible to KITE because they are checkable.
To make them accessible to KITE, just remove the "checkable" property from file `UI/forms/OBSBasic.ui`

![Diff UI/forms/OBSBasic.ui](http://ludo17.free.fr/obs/diff_obsbasic.ui.png)

# Settings Buttons
![Settings Buttons](http://ludo17.free.fr/obs/settings_buttons.png)

Original widgets shown on the left are not buttons but a list of widgets in a QListWidget object which are not accessible to KITE.
This QLisWidget object will be replaced by a QButtonGroup container which will contain QPushButtons, those push buttons are accessible to KITE.