#The Trigger System

Triggers can be used whenever you want something in the level to react to something the player does.

Here's the general idea:

1. When HedgehogController (the component that controls the player) interacts with a level object, it lets any triggers attached to it know that they've been activated.
2. Trigger components send out a signal saying they've been activated, which can be picked up by any components on the level object or any of its parents.
3. Listener (also called Reactive) components receive the signal and then modify themselves, other level objects, and/or the player in response.

Triggers themselves come with the ability to invoke events and play animations, allowing many behaviors to be created without the third step.

##Trigger Types

####Platform

Platform triggers are for solid objects that the player can collide with. This is what most level gimmicks are created with.

Examples: moving platforms, springs, conveyor belts, water surfaces, item boxes

####Area

Area triggers are for large, non-solid objects that the player can enter.

Examples: water, invisible walls

####Object

Object triggers can only be activated manually, and they're often used with effects that don't care what caused them. The common usage is to call their Activate function from the Unity Event of another trigger.

Examples: give rings, hurt/kill player, set gravity, switch collision layer

####Attack

Attack triggers are extensions of area triggers, used for attackable objects.

Examples: badniks, item boxes (in conjunction with platform triggers)

##Trigger Listeners

Listeners are just components that do something in response to a trigger event. Moving platforms, springs, item boxes, etc. are all listeners that subscribe to the appropriate trigger for events.

When you add a listener to a game object, the appropriate trigger is added to the game object as well.