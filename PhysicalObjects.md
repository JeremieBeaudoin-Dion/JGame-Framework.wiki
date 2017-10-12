The PhysicalObjects related to the game are stored in the addGameObjectsHere package. These are stored in the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler) for the current GameThread. It will vary a lot from game to game, but the concept should remain the same.

PhysicalObjects have a Dimension (Position, width, height). Their position is independent from the screen. It can be considered as a position in the game according to the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler). 

They also have a boolean stored witch represent if they are an "obstacle". Any MovingObject will not collide with any other object which is an obstacle when moving.

As can be expected, a isColliding() method is already implemented. Therefore, with [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler) it is very easy to see if two objects collide by calling physicalObject.isColliding(PhysicalObject other).

Each PhysicalObject can return one or many [Displayable](https://github.com/JeremieBeaudoin-Dion/JGame-Framework/wiki/Display) to be shown on screen. In this example, the method

'''
public abstract List<Displayable> getImageObjects(Position cameraPosition);
'''

takes as argument the position of the camera and will then return a List of Displayable with their position changed in order to be put on screen.

There are 2 types of PhysicalObjects already implemented: PhysicalObjectMoving and PhysicalObjectUpdating.

## PhysicalObjectUpdating
Child of PhysicalObject, the PhysicalObjectUpdating has Vision. This will determine which other objects will be passed as argument when the PhysicalObjectUpdating.updated() will be called every frame. It could then interact with these other objects.

## PhysicalObjectMoving
Child of PhysicalObjectUpdating, the PhysicalObjectMoving handles moving by storing the movingOrders in a Set. These orders are recieved with the addToMovingOrders and are not removed unless removeAllMovingOrders() or removeToMovingOrders(Velocity.Direction) is called.

The MovingObject will then move in these directions according to its Velocity. It will not collide with any other object which is an obstacle when moving. Either it will stop moving in that direction or get around the other object.