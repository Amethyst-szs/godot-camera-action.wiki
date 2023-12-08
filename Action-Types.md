# Introduction
Camera Actions are the core of this plugin and how you animate and control camera behavior.
When adding a new node to your scene, you can find CameraAction underneath Node2D.
There are a lot of different camera actions, so lets start with the basics and go from there.

![Screenshot of CameraAction node types](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/28056d73-6f36-4494-9271-4c0ff1bba344)  
*Note: this screenshot was taken during early development and may not be up-to-date*

## Basics and Priority <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraAction.svg" align="right" height="150" width="150" ></a>
Abstract base class for camera actions.
Does nothing itself.
The concepts introduced here are important to get down before learning about more complex camera action nodes.

![Screenshot of priority options in Inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/1e7fc52f-542c-4120-a211-ee2dc8c14ae8)

Priority is how the plugin determines which camera action should be applied to the current Camera2D.
Only one CameraAction can be active at any given time.
If multiple are enabled at the same time, the one with the highest priority will override it.
If an enabled camera action becomes the highest priority, it will take control of the camera.
If two enabled actions share the same priority, the most recently activated one will take priority.

The only other top-level setting on a CameraAction is autostart,
which determines if the action should be enabled as soon as it is ready.

## Transition
All CameraActions have transitions which can be found in the transition section in the Inspector.
These animations will be played when the action takes control of the camera.
Control the animation's duration, easing type, and easing curve all from within the Inspector to perfect the transition.

![Screenshot showing transition curves in Inspector](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/7eab3f98-c4de-4aa3-8554-461a57a89eb4)

## Debugging
The last section of the base CameraAction is the debugging options.
Here you can toggle the visibility of the camera preview box, the limits for how far the camera can travel, and if these should be visible in-game.
Usually, there is no need to modify these settings apart from hiding the camera preview box to make editing your scene easier.
To visualize camera actions in-game, it is recommended to enable `config_show_active_cam` in the manager autoload/singleton, more info in the [CameraActionManager docs](https://github.com/Amethyst-szs/godot-camera-action/wiki/Manager-Singleton)

## Methods
There are two public methods for controlling CameraActions and a few others for checking its state:

`start()`: Enables the CameraAction.
It is not guaranteed the CameraAction will take immediate control over the camera due to [priority](#basics-and-priority-).

`end()`: Disables the action and prevents it from applying to the camera.

`is_enabled()`: Returns whether the action is in the priority queue, transitioning, or controlling the camera.

`is_controlling_camera()`: Returns whether the action is either transitioning or fully controlling the camera.

`is_in_priority_queue()`: Returns whether the action is in the priority queue but not controlling the camera.

## Signals
There are five signals that get emitted by CameraAction nodes.
Use these to help integrate actions into your code!

`action_enabled()`: Emitted when the action has its `start()` method called, regardless of whether it takes control of the camera.

`action_transitioning()`: Emitted when the action starts its transition animation to take control of the camera.

`action_transition_finished()`: Emitted when the transition to take control of the camera is finished.

`action_paused()`: Emitted when the action is interrupted by another action of higher priority.

`action_ended()`: Emitted when the action is manually ended and fully deactivated.

# Camera Action Simple <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionSimple.svg" align="right" height="160" width="160" ></a>
*Inherits CameraAction*

The simplest CameraAction node for the end-user.
Has no control over the camera's position, but can control zoom, rotation, and offset.
Also has optional overrides for the strength of the camera's position and rotation smoothing.
By default, actions won't edit these values.
Once the action ends, the position and rotation smoothing values will be restored to their state before the action was triggered.

**Note**: The Camera2D's `Ignore Rotation` property must be set to false for the rotation control to work.

# Camera Action Fixed <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFixed.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple < CameraAction*

Similar to CameraActionSimple.
Fixes the camera to the position of the action node.
If camera position smoothing is enabled and the camera is a child of a moving node, the camera will shuffle around slightly with the node's movement.
To disable this, set the camera position smoothing to 0.

# Camera Action Follow <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollow.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple < CameraAction*

The go-to camera action for when the Camera2D should follow its parent node.
It is highly recommended to use one of these action nodes if the camera is the child of some player object.
Similar behavior can by achieved with no actions active but this isn't recommended to ensure other actions and camera shake can play out correctly.

A key feature of this node is limiting the camera's position.
Enabling `Apply Limits` in the Inspector will show a bounding box in the editor viewport for how far the camera is able to travel in each direction.
Used to prevent the camera from going too far out in different locations.
![Screenshot showing limits](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/988e2e2c-09e2-43fe-acc0-83943b201529)

# Camera Action Follow Remote <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollowRemote.svg" align="right" height="90" width="90" ></a>
*Inherits CameraActionFollow < CameraActionSimple < CameraAction*

A slight modification to the standard CameraActionFollow, which makes it follow a different node (called the remote node).

# Camera Action Follow Focus <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionFollowFocus.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionFollow < CameraActionSimple < CameraAction*

Similar to the CameraActionFollowRemote node,
CameraActionFollowFocus positions the camera between the camera's parent and another node (called the focus node).

The camera will be positioned at a midpoint between the two nodes – a percentage of the distance between the camera's parent and the focus node.

Useful for talking to NPCs, boss fights, or any other event where you want to frame two nodes in the camera at the same time.

# Camera Action Line <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionLine.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple < CameraAction*

Similar to the CameraActionFollow node,
CameraActionLine positions the camera as closely to its parent as possible while sticking to a line segment.
You can modify the line's angle, as well as the segment's start and end positions.
A preview of the line segment is shown in the viewport.

The last setting in the CameraActionLine node is `Ease Components`.
Normally, both the X and Y vector components of the camera are eased when transitioning onto the line.
Since this action is only locking the X or Y component if the angle is 0° or 90°, this can cause an awkward looking transition as the camera slows down and speeds up.
Specify which axis of the camera's position should be eased when starting this action by setting the ease component.

![Screenshot of Camera Action Line](https://github.com/Amethyst-szs/godot-camera-action/assets/62185604/7e82ce71-8ab5-483e-be66-6fb991987551)

# Camera Action Line Remote <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionLineRemote.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionLine < CameraActionSimple < CameraAction*

A slight modification to the standard CameraActionLine, which makes it follow a different node (called the remote node) while sticking to a line segment.

# Camera Action Path <a href="url"><img src="https://github.com/Amethyst-szs/godot-camera-action/blob/main/addons/camera_action/icon/CameraActionPath.svg" align="right" height="160" width="160" ></a>
*Inherits CameraActionSimple < CameraAction*

The CameraActionPath node must be a child of a PathFollow2D node.
Makes the camera follow a PathFollow2D node, which allows for complex camera animation using paths.

Optionally, the camera can rotate along with the path's direction.
The standard rotation setting from CameraActionSimple and camera shake will still apply, offsetting the rotation from the path.