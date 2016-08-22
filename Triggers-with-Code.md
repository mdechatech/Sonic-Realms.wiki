##The Base Listeners

There are three base classes for listeners: `ReactivePlatform`, `ReactiveArea`, and `ReactiveObject`.
Each has a simple interface for reacting to various trigger events. `AttackTrigger` currently has no base listener class, but it should be easy enough to subscribe to its events.

When you inherit from one of these base classes, you're provided with overridable methods which are called whenever the appropriate event is invoked.

`ReactivePlatform` and `ReactiveArea` can even change how the player collides with an object - the base listeners provide overridable methods for this as well.

##Overview

Here's an overview of what's provided by each base listener:

####ReactivePlatform
######Modifiers
Symbol | Purpose
--- | ---
`bool IsSolid(TerrainCastHit hit)` | Given the collision data in `hit`, determine if the player should collide with the platform.
`bool IsOnSurface(TerrainCastHit hit)` | Given the collision data in `hit`, determine if the trigger should send out surface events for the player. Note that this doesn't affect physics, only whether events are invoked.

######Callbacks
Symbol | Purpose
--- | ---
`OnPlatformEnter(TerrainCastHit hit)` | Called when a player collides with the platform.
`OnPlatformStay(TerrainCastHit hit)` | Called on every `FixedUpdate` while a player is colliding with the platform.
`OnPlatformExit(TerrainCastHit hit)` | Called when a player stops colliding with the platform.
`OnSurfaceEnter(TerrainCastHit hit)` | Called when a player starts standing on the platform's surface.
`OnSurfaceStay(TerrainCastHit hit)` | Called on every `FixedUpdate` while the player is standing on the platform's surface.
`void OnSurfaceExit(TerrainCastHit hit)` | Called when a player stops standing on the platform's surface.

####ReactiveArea
######Modifiers
Symbol | Purpose
--- | ---
`bool IsInside(Hitbox hitbox)` | Determine if the given `hitbox` is inside the area. If it is, the trigger will send out area events for it. The trigger already knows the player and the area are colliding when this is called, so there's no need for collision logic here - only super special conditions belong in the method.

######Callbacks
Symbol | Purpose
--- | ---
`OnAreaEnter(Hitbox hitbox)` | Called when a player hitbox enters the area.
`OnAreaStay(Hitbox hitbox)` | Called on every `FixedUpdate` while the player is inside the area.
`OnAreaExit(Hitbox hitbox)` | Called when a player hitbox leaves the area.

####ReactiveObject

There are two different sets of callbacks for activation which may be confusing - but the distinction only matters in multiplayer. You only ever need to override the `OnActivate` set of callbacks in single player.

######Callbacks
Symbol | Purpose
--- | ---
`OnActivate(HedgehogController controller)` | Called when the object is activated.
`OnActivateStay(HedgehogController controller)` | Called on every `FixedUpdate` while the object is activated.
`OnDeactivate(HedgehogController controller)` | Called when the object is deactivated.
`OnActivatorEnter(HedgehogController controller)` | Called when a player starts activating the object. If `AllowMultiple` is true, this is called even if the object is already being activated by another player.
`OnActivatorStay(HedgehogController controller)` | Called for every player that is activating the object. If `AllowMultiple` is false, this is called only for the first player that activated it.
`OnActivatorExit(HedgehogController controller)` | Called when a player stops activating the object. If `AllowMultiple` is true, this is called even if the object remains activated by another player.

##Examples

A short example for `ReactiveArea` can be found in [`BoostPad`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Level/Objects/BoostPad.cs).

A short example of how `ReactivePlatform`'s `IsSolid` can be used can be found in [`Ledge`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Level/Platforms/Ledge.cs); for an example of how callbacks can be used, see [`ConveyorBelt`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Level/Platforms/ConveyorBelt.cs).

A short example of `ReactiveObject` can be found in [`HurtPlayer`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Level/Effects/HurtPlayer.cs).