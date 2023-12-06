# Config Settings

This plugin comes bundled with an autoload/singleton called `CameraActionManager` which mainly serves as a backend to handle various parts of the different nodes. It includes several different configuration options. These settings can be modified through code or through the `Remote` tab of the scene tree while your application is running.  

`config_show_active_cam`: This is a debugging tool, it will display the box and limits of the currently active camera while in game, super useful for testing and perfecting your cameras!

`config_shake_strength`: This a float value from 0 to 1 applied as a factor to camera shake strength. It is highly recommended to allow the player to modify this value and adjust the strength of camera shakes for themselves. Many people experience motion sickness or struggle with camera shake in general, accessibility is key!  
  
`config_update_mode`: This controls if the CameraActions update the Camera2D's parameters during the regular `_process()` or `_physics_process()` function. Make sure this works for your game and camera to prevent jittery movement.  
  
`config_override_cam`: By default, all CameraActions will target the active camera in the main viewport, however if you wish to manually specify a camera you can do that here.

# Signals
The manager is also a global place for signals about camera updates, detailed below:  
  
`signal action_started(action: CameraAction)`: Emitted whenever a new action is started, includes the activated action as a parameter
  
`signal action_ended(action: CameraAction)`: Emitted whenever the active action is ended, includes the now inactive action as a parameter
  
`signal highest_priority_changed(priority: PriorityType)`: Emitted when the highest priority level is changed, either increasing or decreasing