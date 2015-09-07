** The info here is outdated! It will be updated today. **

This package makes it easy to get up and running with Sonic-style physics.

### Setup

Download the .unitypackage.

Open up a project.

Go to **Assets > Import Package > Custom Package...** and open the .unitypackage, or...
Open the .unitypackage in a file explorer.

#### Setting up the Hedgehog Controller

Add a default actor through **GameObject > Hedgehog > Actors > Default**.

In the object's inspector view, modify **Hedgehog Controller > Collision > Initial Terrain Mask** and add whatever layers your terrain is on.

The controller will collide with any game objects with Collider2D's on those layers.

#### Setting up Path Switchers

These things are what allow you to make loops, multiple paths, and other nifty stuff.

Add a path switcher through **GameObject > Hedgehog > Special > Path Switcher**

Put your terrain on two different layers. We'll call them "Terrain 1" and "Terrain 2".

Set **"If Terrain Mask Has"** to "Terrain 1".

Set **"Add Layers"** to "Terrain 2".

Set **"Remove Layers"** to "Terrain 1".

Congratulations! your player will now collide with "Terrain 2" when it hits the path switcher.

#### I Can't Even

Check out the example scene in **Hedgehog / Examples / Scenes / Example 1.unity** for functional terrain, path switchers, and a default actor.