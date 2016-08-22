##`MoveManager`

The `MoveManager` is a layered finite state machine much like Unity's Mecanim, holding `Move`s as states. Rather than the manager defining transitions, the moves themselves decide when they should be performed, stopped, or even if they should force a different move to be performed.

####`MoveLayer`
Each layer in the `MoveManager` is defined by the `MoveLayer` enum. Only one move can be active in one layer at any time. If a move is performed and its layer has an active move, the active move is instantly ended and replaced by the new one.

By default, however, all moves are part of `MoveLayer.None` which, as a special case, allows infinite active moves at any time. To change a move's layer override its `Layer` property.

##`Move`
A move has three possible states: `Unavailable`, `Available`, and `Active`.

####The Lifecycle
While a move is in a move manager, it has various overridable methods and properties called on it:

Symbol | Purpose
--- | ---
`OnManagerAdd()` | Use this for initialization. Called when the move is first added to a manager.
`bool Available` | While unavailable, the move becomes available if this property returns true.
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