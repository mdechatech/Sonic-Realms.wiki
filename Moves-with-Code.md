##MoveManager

The [`MoveManager`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Core/Moves/MoveManager.cs) is a layered finite state machine much like Unity's Mecanim, holding [`Move`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Core/Moves/Move.cs)s as states. Rather than the manager defining transitions, the moves themselves decide when they should be performed, stopped, or even if they should force a different move to be performed.

####MoveLayer
Each layer in the `MoveManager` is defined by the `MoveLayer` enum. Only one move can be active in one layer at any time. If a move is performed and its layer has an active move, the active move is instantly ended and replaced by the new one.

By default, however, all moves are part of `MoveLayer.None` which, as a special case, allows infinite active moves at any time.

Below are the most useful methods and properties in `Move` and `MoveManager`.

####Controlling the Move Manager
######Information

Symbol | Purpose
--- | ---
`Move Get(MoveLayer layer)` | Returns the active move in given the move layer.
`this[MoveLayer layer]` | Same as the above. An example call would be `MoveManager[MoveLayer.Control]`.
`Move Get<TMove>()` | Returns the move of the given type, if any.
`bool IsActive<TMove>()`, `bool IsAvailable<TMove>()`, `bool End<TMove>()` | Self-explanatory
`bool Perform<TMove>(bool force, bool mute)` | Performs the move of the given type, if any. If `force` is true, the move will be performed even if it's unavailable.
##Moves

####Controlling a Move
######Information

Symbol | Purpose
--- | ---
`Move.State CurrentState` | A move has three possible states: `Unavailable`, `Available`, and `Active`.
`MoveLayer Layer` | The move's layer. Override this property to set it.
`HedgehogController Controller` | If the move has a manager, a reference to the player that owns it.

######Control

Symbol | Purpose
--- | ---
`bool AllowShouldPerform` | Whether the move can be performed by the usual means. Usually `ShouldPerform` checks for player input, so setting this to `false` should disable player input for this move.
`bool AllowShouldEnd` | Whether the move can be ended by the usual means. This could be through input or just the current situation of the game.
`bool Muted` | Whether the move plays audio clips when performed.

Move also comes with the methods `Perform(bool force, bool mute)`, `End()`, `Add(MoveManager manager)`, and `Remove()`, which are all just wrappers for the `MoveManager` methods shown above.

####Creating a Move
######The Lifecycle
While a move is in a move manager, it has various overridable methods and properties called on it:

Symbol | Purpose
--- | ---
`OnManagerAdd()` | Use this for initialization. Called when the move is first added to a manager.
`bool Available` | While unavailable, the move becomes available if this property returns true. By default, this property always returns true.
`bool ShouldPerform` | While available, the move is performed if this property returns true.
`OnActiveEnter()` | Called when the move starts being active.
`OnActiveUpdate()` | Called on every `Update` while the move is active.
`OnActiveFixedUpdate()` | Called on every `FixedUpdate` while the move is active.
`OnActiveExit()` | Called when the move is ended.
`bool ShouldEnd` | While active, the move is ended if this property returns true.
`OnManagerRemove()` | Called when the move manager removes the move. You'll only need to override this if the move is part of a temporary powerup, or manipulated with some sort of voodoo.

Typically, `Available` will check for physics conditions, such as whether the player is on the ground.
`ShouldPerform` should then check for player input. The idea is that if a move is available, then the current situation makes it performable and it only needs player input to be performed.

It's strongly recommended that move logic is contained within these lifecycle methods and properties. It's perfectly safe, however, to use `Start()`, `Update()` for other stuff such as visual effects.

##Examples

The [`Push`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Core/Moves/Push.cs) move is a good example of how `Available`, `ShouldPerform`, and `ShouldEnd` might be implemented.

The [`Spindash`](https://github.com/mdechatech/Sonic-Realms/blob/master/Assets/Scripts/SonicRealms/Core/Moves/Spindash.cs) move is a good example of what might go on in the `OnActive...` methods.