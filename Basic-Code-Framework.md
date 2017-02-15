### Framework

The Code all starts with an `Ash` object. This object will manage everything. The `Ash` object puts in its fair share and has a few objects of its own that each manage their own category, (or have other objects to do the same). A few examples of those objects are as follows:

1. A `Timer` object which manages the game's time & game loop and schedules physics and rendering to update.
2. A `Window` object which manages the game's window.
3. A `World` object which manages the objects and entities in the game.

The code begins to branch out, in terms of objects, starting with an `Ash` object, then going to a `Window`, `Timer`, and a `World`. Each of these sub-objects have their own implementation and add their bit to the overall program, and may contain more objects which do the same, making a branched out, tree design. For more information, see the documentation.