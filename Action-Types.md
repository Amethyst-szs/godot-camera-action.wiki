# Introduction
Camera Actions are the core of this plugin and how you animate and control camera behavior. When adding a new node to your scene, you can find CameraAction underneath Node2D. There are a lot of different kinds of camera actions, so lets start with the basics and then go from there.  
  
![Screenshot of CameraAction node types](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/28056d73-6f36-4494-9271-4c0ff1bba344)  
*Note: this screenshot was taken during early development, there may be changes or new nodes in your version not shown in this screenshot*  
  
## Basics and Priority <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraAction.svg" align="right" height="150" width="150" ></a>
The base CameraAction node cannot be used on its own, you need to use an inherited type. The concepts introduced here are important get down before going into the more complicated complex camera action nodes.
  
![Screenshot of priority options in inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/1e7fc52f-542c-4120-a211-ee2dc8c14ae8)
  
Priority is how the plugin determines which camera action should be applied to the current Camera2D. If multiple are active at the same time, the one with the highest priority will overrule it. If an enabled camera action of a lower priority becomes the highest priority, it will automatically take over the camera. If two enabled actions share the same priority, the most recently activated one will take priority.  
  
The only other top level setting on a CameraAction is autostart, which determines if the action should be active as soon as it is ready.  

## Transition
  
CameraActions all have transitions which can be found in the transition group in the inspector. These animations will be played when the action starts controlling the camera (whether that be because it was just started or became highest priority). Control the duration, easing type, and easing curve of this animation all from within the inspector to perfect the transition from the old action to this new action.  
  
![Screenshot showing transition curves in inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/7eab3f98-c4de-4aa3-8554-461a57a89eb4)  

## Debugging
  
The last inspector section for the base CameraAction is the debugging options. Here you can toggle the visibility of the camera preview box, the limits for how far the camera can travel, and if these should be visible in game. Generally speaking, you won't need to modify these settings outside of hiding the camera preview box to make editing your scene easier. To visualize camera actions in game, it is recommended to enable `config_show_active_cam` in the manager autoload/singleton, more info in the [CameraActionManager docs](https://github.com/Amethyst-szs/godot-camera-action/wiki/Manager-Singleton)  
  
## Methods
There are two public methods for controlling CameraAction, and a few others for checking its state:  
  
`start()`: Make your action start applying to the camera if it is highest priority. If it isn't highest priority, it will wait to be highest priority and then start. If another action is started with higher priority, it will override this action. If this higher priority action ends, this action will take control of the camera again automatically.  
  
`end()`: Disable your action and prevent it from applying to the camera  
  
`is_enabled()`: Checks if this action is in the priority queue, transitioning, or controlling the camera  
  
`is_controlling_camera()`: Checks if this action is either transitioning or fully controlling the camera  
  
`is_in_priority_queue()`: Checks if the action is in the priority queue but not controlling the camera  

## Signals
There are five different signals that get emitted by CameraAction nodes. Use these to help integrate your actions into your code!  
  
`signal action_enabled`: Fired when the action has its "start" method called, regardless of taking control of camera

`signal action_transitioning`: Fired when the action starts its transition animation to take control of the camera

`signal action_transition_finished`: Fired when the transition is finished and it is fully controlling the camera

`signal action_paused`: Fired when the action is interrupted by another action of higher priority

`signal action_ended`: Fired when the action is manually ended and fully deactivated

# Camera Action Simple <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionSimple.svg" align="right" height="160" width="160" ></a>
*Inherits CameraAction*  
  
The lowest level CameraAction node for the end-user. Has no control over camera positioning, but can control zoom, rotation, offset, and some optional overrides.  
  
*Note: You need to have "Ignore Rotation" on your Camera2D set to false for the rotation control to work.*  
  
As for the optional overrides, these let you change the strength of the camera's position and rotation smoothing. By default, camera actions won't touch these values, but you want you can change them for the specific action. Once this camera action ends, the position and rotation smoothing values will be restored to their original state before this action was triggered.

# Camera Action Fixed <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFixed.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

Similar to Camera Action Simple. Fixes the camera to to the position of this action node. If camera position smoothing is enabled and the camera is a child of a moving node, the camera will shuffle around slightly with the node's movement. This can look good, but if you wish to disable it, override the camera position smoothing in the inspector.

# Camera Action Follow <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollow.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

The go-to camera action for when your Camera2D should follow its parent node. It is highly recommended to use one of these action nodes if your camera is the child of some player object. You can just have no camera actions active and you'll get similar behavior, though this isn't recommended to ensure other camera actions and camera shake can play out correctly.

One key feature of this node is configuring the limits of the camera. Enabling "Apply Limits" in the inspector will show a bounding box in the editor viewport for how far the camera is able to travel in each direction. Used for preventing the camera going too far out in different locations.
![Screenshot showing limits](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/988e2e2c-09e2-43fe-acc0-83943b201529)

# Camera Action Follow Remote <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollowRemote.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionFollow -> CameraActionSimple -> CameraAction*  

A slight modification to the standard Camera Action Follow. When placing down this node, you'll receive a warning that you need to set a remote node. The node you select will be the target position of the camera while this action is active. This allows you to "re-parent" your camera onto another node and track it as it moves around the scene.  
  
*Note: This does not actually change the parent of the Camera2D, but functionally there is no difference*  

# Camera Action Follow Focus <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollowFocus.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionFollow -> CameraActionSimple -> CameraAction*  

Similar to the Camera Action Follow Remote type, but you need to set a focus node and midpoint. This will position the camera between the camera's parent and this focus node. The midpoint is any number between 0 and 1, representing 0% to 100% of the distance between the camera parent and the focus node. Very useful for NPC talking, boss fights, or any other event where you want to frame two nodes in the camera at the same time.

# Camera Action Line <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionLine.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

Similar in concept to the follow action type, however it sticks to a specific line segment. The camera will follow its parent's position as close as it can, but won't leave the fixed line segment. You can modify the angle of the line, as well as it's start and end distance. You can preview this line by looking in the editor viewport.  
  
The only other customizable setting in the line node is the "Ease Components". When transitioning into the action line, normally both the X and Y vector components of the camera are eased. However, since this action is only locking the X or Y component if the angle is 0° or 90°, this can cause an awkward looking transition as the camera slows down and speeds up. By setting the ease component, you can specify which axis of the camera's position should be eased when starting this action.

![Screenshot of Camera Action Line](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/7e82ce71-8ab5-483e-be66-6fb991987551)

# Camera Action Line Remote <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionLineRemote.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionLine -> CameraActionSimple -> CameraAction*  

A slight modification to Camera Action Line. When placing down this node, you'll receive a warning that you need to set a remote node. The node you select will be the target position of the camera while this action is active. This allows you to "re-parent" your camera onto another node and track it as they move around the scene, while still sticking the camera onto a fixed line segment!  
  
*Note: This does not actually change the parent of the Camera2D, but functionally there is no difference*  

# Camera Action Path <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionPath.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple -> CameraAction*  

This node must be a child of a PathFollow2D node. Allows the camera to follow a PathFollow2D node, allowing for easy camera animation using paths.  
  
The only additional configurable setting for this is if the camera should rotate along with the path's direction. The standard rotation setting from Camera Action Simple will still apply, offsetting the rotation from the path.