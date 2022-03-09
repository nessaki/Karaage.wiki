# Where to Start?
If you are using a Karaage character / base avatar or one that was created with Avastar™ (or rigged with either product), you are ready for posing. In fact, you are just a few clicks away from making your first pose. So smile and strike a pose:

File -> Open template -> Karaage textured.
Select the rig (armature) in object mode. (it should already have been selected.).
Switch from Object mode to Pose mode.

Note: You can select other templates or even a saved blend file with your character / avatar in it. However, for pose creation this is the most straight forward and quickest way so will be covered here.

Karaage displays all bones as light green circles by default. You may select the circles and move them around (use keyboard shortcut: “g”) and or rotate them (use keyboard shortcut:”r”) . However, these actions you do to one bone can potentially affect other connected bones as well.

That is: Karaage has built-in constraints which cause connected (chained) bones to move all together in a somewhat natural way. This chained movement is also known as "Targetless IK"

You should now be able to go ahead and grab the bones and move them around until the character is posed as you desire. 
However there is some additional information about Targetless IK that you might find helpfult: (add info here)

# Finishing the Pose
By now you have learned:

* How to move bones with the “r” and “g” shortcuts.
* How to use the Auto IK Chain controller.
* You know a bit about the 3D Manipulator.
So please go ahead and tweak the hand pose further by moving and rotating the affected bones to your wishes. Then go on with posing the right hand. And at the end of your work you have created something similar to the image on the right side (or something very different of course when you prefer to create your own pose).


But please take care here. Normally you also want to adjust the Torso bone to get a bit more life into the character and let it look less static. How you pose your characters is your personal taste and from here on it is up to your artistic eye to decide how to finish this task. It is also very helpful if you have some knowledge about anatomy.

# Animation and Pose
An _animation_ can be thought of as something dynamic, many poses changing and displayed over time. A _pose_ is something static. The character does not move.

While correct, technically a pose is exactly the same as an animation. The “set of changing poses” simply has one pose which loops over and over.

For a pose all that needs to be specified is where the bones will be positioned. We could just record all bone locations, but practically only the changed bones need to be recorded. You record the changed bones by creating Keyframes in the Timeline.

# Timeline and Keyframes
The _Timeline_: is the record of animation changes over time. Thus whatever movement happens for whichever bone, you find the information in the timeline.You find the timeline in the lower part of the default Blender screen. There is also a timeline cursor available, a blue vertical line, initially set at position 1 (one) in the timeline. Note that timelines are always attached to Objects. In our case the timeline is attached to the Avastar Armature.

A _Keyframe_: is a set of bones and their transformation data (location, rotation, scales) at a specific point in time. A keyframe does not need to store all character bones. It is enough when it stores just the changed bones since the last keyframe.
