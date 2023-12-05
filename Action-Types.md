# Introduction
Camera Actions are the core of this plugin and the main way to animate and control camera behavior! When adding a new node to your scene, you can find CameraAction underneath Node2D. There are a lot of different kinds of camera actions, so lets start with the basics and then go from there.  
  
![Screenshot of CameraAction node types](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/28056d73-6f36-4494-9271-4c0ff1bba344)  
*Note: this screenshot was taken during early development, there may be changes or new nodes in your version not shown in this screenshot*  
  
## Basics and Priority
<a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraAction.svg" align="right" height="250" width="250" ></a>
CameraAction cannot be used on its own, you need to use one of its many sub-types, however the concepts introduced here are important get down before going into the more complicated action nodes. Starting with, priority!  
  
![Screenshot of priority options in inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/1e7fc52f-542c-4120-a211-ee2dc8c14ae8)
  
Priority is how the plugin determines which camera action should be applied to the camera. If multiple are active at the same time, the one with the highest priority will overrule it. If an enabled action of a lower priority becomes the highest priority, it will automatically take over the camera. If two enabled actions share the same priority, the most recently activated one will take priority.  
  
The only other top level setting on a CameraAction is autostart, which simply determines if the action should be active as soon as it loads.  

## Transition
  
CameraActions all have transitions which can be found in the transition group in the inspector. These animations will be played whenever the action starts controlling the camera (whether that be because it was just started or became highest priority). You can control the duration, easing type, and easing curve of this animation all from within the inspector to perfect the transition from the current camera to this new action.  
  
![Screenshot showing transition curves in inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/7eab3f98-c4de-4aa3-8554-461a57a89eb4)  

## Debugging
  
The last important section for the standard CameraAction is the debugging group. Here you can toggle the visibility of the camera and limits for this action, as well as if they should be visible in game. Generally speaking you won't need to modify these settings outside of hiding the overlay of where the camera will be to make editing your scene easier. To visualize camera actions in game, it is generally recommended to enable `config_show_active_cam` in the manager, more info in the CameraActionManager docs  
  
## Methods
There are only two important methods to remember for CameraAction:  
  
`start()` will make your action start applying to the camera if it is highest priority  
  
`end()` which will disable your action and prevent it from applying to the camera

# Camera Action Simple
<a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionSimple.svg" align="right" height="200" width="200" ></a>
The most basic kind of CameraAction node that you can use on its own. Has no control over camera positioning, but can animate zoom, rotation, offset, and some optional overrides.  
  
There's very little to note about the zoom and offset properties, but one note about the degrees/rotation property. You need to have "Ignore Rotation" on your Camera2D set to false so that the camera is actually allowed to rotate!  
  
As for the optional overrides, these let you change the activeness and strength of the camera's position and rotation smoothing. By default, camera actions won't touch these values, but if you want you can change them for the specific action. Once this camera action ends, the position and rotation smoothing values will be restored to their original state before this action was triggered.

# Camera Action Fixed
<a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFixed.svg" align="right" height="200" width="200" ></a>
Placeholder