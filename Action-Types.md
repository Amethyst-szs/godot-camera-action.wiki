# Introduction
Camera Actions are the core of this plugin and the main way to animate and control camera behavior! When adding a new node to your scene, you can find CameraAction underneath Node2D. There are a lot of different kinds of camera actions, so lets start with the basics and then go from there.  
  
![Screenshot of CameraAction node types](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/28056d73-6f36-4494-9271-4c0ff1bba344)  
*Note: this screenshot was taken during early development, there may be changes or new nodes in your version not shown in this screenshot*  
  
## Basics and Priority <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraAction.svg" align="right" height="150" width="150" ></a>
CameraAction cannot be used on its own, you need to use one of its many sub-types, however the concepts introduced here are important get down before going into the more complicated action nodes. Starting with, priority!  
  
![Screenshot of priority options in inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/1e7fc52f-542c-4120-a211-ee2dc8c14ae8)
  
Priority is how the plugin determines which camera action should be applied to the camera. If multiple are active at the same time, the one with the highest priority will overrule it. If an enabled action of a lower priority becomes the highest priority, it will automatically take over the camera. If two enabled actions share the same priority, the most recently activated one will take priority.  
  
The only other top level setting on a CameraAction is autostart, which simply determines if the action should be active as soon as it loads.  

## Transition
  
CameraActions all have transitions which can be found in the transition group in the inspector. These animations will be played whenever the action starts controlling the camera (whether that be because it was just started or became highest priority). You can control the duration, easing type, and easing curve of this animation all from within the inspector to perfect the transition from the current camera to this new action.  
  
![Screenshot showing transition curves in inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/7eab3f98-c4de-4aa3-8554-461a57a89eb4)  

## Debugging
  
The last important section for the standard CameraAction is the debugging group. Here you can toggle the visibility of the camera and limits for this action, as well as if they should be visible in game. Generally speaking you won't need to modify these settings outside of hiding the overlay of where the camera will be to make editing your scene easier. To visualize camera actions in game, it is generally recommended to enable `config_show_active_cam` in the manager, more info in the [CameraActionManager docs](https://github.com/Amethyst-szs/godot-camera-action/wiki/Manager-Singleton)  
  
## Methods
There are only two important methods to remember for CameraAction:  
  
`start()` will make your action start applying to the camera if it is highest priority  
  
`end()` which will disable your action and prevent it from applying to the camera

# Camera Action Simple <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionSimple.svg" align="right" height="160" width="160" ></a>
*Inherits CameraAction*  
  
The most basic kind of CameraAction node that you can use on its own. Has no control over camera positioning, but can animate zoom, rotation, offset, and some optional overrides.  
  
There's very little to note about the zoom and offset properties, but one note about the degrees/rotation property. You need to have "Ignore Rotation" on your Camera2D set to false so that the camera is actually allowed to rotate!  
  
As for the optional overrides, these let you change the activeness and strength of the camera's position and rotation smoothing. By default, camera actions won't touch these values, but if you want you can change them for the specific action. Once this camera action ends, the position and rotation smoothing values will be restored to their original state before this action was triggered.

# Camera Action Fixed <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFixed.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

Extremely similar to Camera Action Simple, however it fixes the camera in a specific location determined by the position of this action node. If camera position smoothing is enabled and the camera is a child of your player actor, it will shuffle slightly to your players movement. This can look good, but if you wish to disable it, override the camera position smoothing in the Camera Action Simple settings and disable it.

# Camera Action Follow <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollow.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

The go-to camera action for when your camera should follow its parent like the normal Godot behavior! It is highly recommended to use one of these action nodes if your camera is the child of some player object, as this will let the camera continue to follow that object normally while ensuring you get all the benefits of the Camera Action system at the same time.  

One key feature of this node is configuring the limits of the camera. Enabling "Apply Limits" will show a bounding box in the editor viewport for how far the camera is able to travel in each direction. Super handy for preventing the camera going too far out in different locations.
![Screenshot showing limits](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/988e2e2c-09e2-43fe-acc0-83943b201529)

# Camera Action Follow Remote <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollowRemote.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionFollow -> CameraActionSimple -> CameraAction*  

A slight modification to the standard Camera Action Follow. When placing down this node, you'll receive a warning that you need to set a remote node. The node you select will be the target position of the camera while this action is active. This allows you to essentially re-parent your camera onto another node and track it as they move around the scene!

# Camera Action Follow Focus <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollowFocus.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionFollow -> CameraActionSimple -> CameraAction*  

A modification of the standard Camera Action Follow. Similar to the follow remote type, you need to set a "focus" node here, as well as a midpoint number between 0 and 1. This will position the camera between the camera's parent and this focus node. Very useful for NPC talking, boss fights, or any other event where you want to frame two nodes in the camera at the same time.

# Camera Action Line <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionLine.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

Similar in concept to the follow action type, however it sticks to a specific line segment. The camera will follow its parent's position as close as it can but won't leave the line it has assigned. You can modify the angle of the line, as well as it's start and end distance. You can preview this line by looking in the editor viewport.  
  
The only other customizable setting in the line node is the "Ease Components". When transitioning into the action line, normally both the X and Y vector components of the camera are eased. However, since this action is only locking the X or Y component if the angle is 0° or 90°, this can cause an awkward looking transition as the camera slows down and speeds up. By setting the ease component, you can specify which axis of the camera's position should be eased when starting this action.

![Screenshot of Camera Action Line](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/7e82ce71-8ab5-483e-be66-6fb991987551)

# Camera Action Line Remote <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionLineRemote.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionLine -> CameraActionSimple -> CameraAction*  

A slight modification to Camera Action Line. When placing down this node, you'll receive a warning that you need to set a remote node. The node you select will be the target position of the camera while this action is active. This allows you to essentially re-parent your camera onto another node and track it as they move around the scene, while still sticking the camera onto a fixed line segment!

# Camera Action Path <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionPath.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

This action type must be a child of a PathFollow2D node! Functioning a lot like a follow type camera action, this allows the camera to follow a PathFollow2D node, allowing for easy camera animation using paths.  
  
The only additional configurable setting for this is if the camera should rotate along with the path.