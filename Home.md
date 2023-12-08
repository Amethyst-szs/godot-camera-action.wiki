# Godot Camera Action Docs
***A tool for animating and controlling Camera2Ds in Godot***  
  
***
*Documentation draft by Amethyst-szs, revisions by EvelynTSMG*  
  
The backbone of this plugin is the new node, CameraAction! These serve as fast and powerful ways to animate and control behavior of your Camera2Ds.
There are many ways to interact with these actions and many many different kinds of actions, so take a look through the table of contents and get started!  

# Table of Contents
 - [Action Types](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types)
   - [Introduction](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#introduction)
     - [Priority system and other basics](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#basics-and-priority-)
     - [Transitions](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#transition)
     - [Debugging](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#debugging)
     - [Methods](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#methods)
     - [Signals](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#signals)
   - [Camera Action Simple](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-simple-)
   - [Camera Action Fixed](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-fixed-)
   - [Camera Action Follow](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-follow-)
   - [Camera Action Follow Remote](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-follow-remote-)
   - [Camera Action Follow Focus](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-follow-focus-)
   - [Camera Action Line](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-line-)
   - [Camera Action Line Remote](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-line-remote-)
   - [Camera Action Path](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Types#camera-action-path-)
 - [Action Triggers](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Triggers)
   - [Camera Area 2D](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Triggers#camera-area-2d-)
   - [Camera Action Switch](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Triggers#camera-action-switch-)
   - [Camera Action Sequence](https://github.com/Amethyst-szs/godot-camera-action/wiki/Action-Triggers#camera-action-sequence-)
 - [Camera Shake](https://github.com/Amethyst-szs/godot-camera-action/wiki/Camera-Shake)
   - [Introduction](https://github.com/Amethyst-szs/godot-camera-action/wiki/Camera-Shake#introduction)
   - [Methods](https://github.com/Amethyst-szs/godot-camera-action/wiki/Camera-Shake#methods)
   - [Properties](https://github.com/Amethyst-szs/godot-camera-action/wiki/Camera-Shake#properties-)
 - [Manager Autoload](https://github.com/Amethyst-szs/godot-camera-action/wiki/Manager-Autoload)