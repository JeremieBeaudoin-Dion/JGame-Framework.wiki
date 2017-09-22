The PhysicalObjects package contains all Game Objects that are stored in the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler). It will vary a lot from game to game, but the concept should remain the same.

PhysicalObjects have a Dimension (Position, width, height). Their position is independent from the screen. It can be considered as a position in the game according to the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler). 

As can be expected, a isColliding() method is already implemented. Therefore, with [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler) it is very easy to see if two objects collide by calling physicalObject.isColliding(PhysicalObject other).

Each PhysicalObject can return one or many [Images](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/Images) to be shown on screen. In this example, the method
'''
public abstract List<ImageObject> getImageObjects(Position cameraPosition);
'''
takes as argument the position of the camera and will then return a List of ImageObjects with their position changed in order to be put on screen.