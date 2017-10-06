This package contains all necessary elements to show images on screen with the ImageHandler class.

The [ImageHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ImageHandler-Class) takes ImageObjects, which can be put on screen because of their Dimension. The dimension consists of a Position on screen, a width and a height.

The Position is simply a point with two integer values instead of doubles. Because most methods when dealing with pixels use integers, it was simpler to create a new class than use the Java Point. 

These ImageObjects all come from a PhysicalObject. Therefore, to be put on screen, a basic object of the game will return one or many ImageObjects in the ObjectHandler which then will be put on screen by the [ImageHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ImageHandler-Class).