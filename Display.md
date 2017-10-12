This package contains all necessary elements to show images on screen with the ImageHandler class.

The [ImageHandler](https://github.com/JeremieBeaudoin-Dion/JGame-Framework/wiki/ImageHandler) takes Displayables, which can be put on screen either by calling getImage() or getShape(). Each Displayables have a DEPTH or a Position. The Depth will determine the order in which the ImageHandler will display the Displayables on screen. This decides which Displayable is on to of which.

The Position is simply a point with two integer values instead of doubles. Because most methods when dealing with pixels use integers, it was simpler to create a new class than use the Java Point. When using Java.Shape, the Position will be set automatically, but not with images.

These Displayables all come from a PhysicalObject. Therefore, to be put on screen, a basic object of the game will return one or many Displayables in the ObjectHandler which then will be put on screen by the [ImageHandler](https://github.com/JeremieBeaudoin-Dion/JGame-Framework/wiki/ImageHandler).