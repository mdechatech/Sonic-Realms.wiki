###### Hedgehog > Scripts > Utils > CollisionMode.cs

A controller's **Collision Mode** defines how it will collide with terrain. **If you're not sure which one to use, go for "Tags".**

The **Path Switcher** also requires a Collision Mode. Make sure that your path switchers and controllers have the same Collision Mode, or they won't be able to trigger!

# The Collision Modes
#### CollisionMode.Layers
The controller will collide with all game objects whose layers fit in a **layer mask**.

* Pros
 * The fastest method
 * Interface is a bit simpler
* Cons
 * **Limited to 32 layers**
 * Scenes must be kept in the same project

#### CollisionMode.Tags
The controller will collide with all game objects whose tags are contained in a **tag list** (just an array of strings).

* Pros
 * No limit on the number of tags (well, unless you consider 10,000 a limit)
* Cons
 * Scenes must be kept in the same project
 * Performance hit

#### CollisionMode.Names
The controller will collide with all game objects whose names, or parents' names, or parents' parents' names - and so on - are contained in a **name list** (just an array of strings).

* Pros
 * **No dependence on tags or layers: scenes can exist in any project!**
* Cons
 * Possibility of naming conflicts
 * Biggest performance hit

# Choosing the Right Collision Mode
Again, **if you're not sure which one to use, go for "Tags".** That being said...

* **Don't be afraid of performance hits.** Any noticeable lag coming from your project will probably be due to graphics. Don't optimize blindly, and don't optimize prematurely. Remember, you have a [Profiler](http://docs.unity3d.com/Manual/Profiler.html)!

* **CollisionMode.Layers** is not recommended.
 * The performance just isn't worth it.
 * Layers have many more uses outside of Hedgehog, and you might find yourself running out of them in the future!
* **CollisionMode.Names** is great for level sharing.
 * Anyone with the engine can play your scene right out of the box, albeit without any art assets. That's why the example scenes use this mode!
* **CollisionMode.Tags** is the best of both worlds.
 * There's no ugly 32 limit on tags, unlike layers.
 * You won't be able to share scenes anymore once you start putting in art and sound, so CollisionMode.Names will probably become useless anyway.