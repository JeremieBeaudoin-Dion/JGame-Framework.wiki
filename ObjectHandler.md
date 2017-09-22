The ObjectHandler will contain all [PhysicalObjects](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/PhysicalObjects) and update them as the game goes on.

The most important method of the ObjectHandler is _get()_. It will call all [PhysicalObjects](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/PhysicalObjects) and get their
[ImageObjects](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/Images) to be put on screen. In this example, a Camera is used and ObjectHandler will only return 
the ImageObjects of PhysicalObjects that collide with the Camera.

'''
public List<ImageObject> get() {
        List<ImageObject> imagesToShowOnScreen = new LinkedList<>();

        for (PhysicalObject object : allGameObjects) {
            if (camera.isWithinBounds(object)) {
                imagesToShowOnScreen.addAll(object.getImageObjects(camera.getDimension().getPosition()));
            }
        }

        return imagesToShowOnScreen;
}
'''

The ObjectHandler will vary a lot from game to game, as it will handle most game objects
and how they will move on screen. See [PhysicalObjects](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/PhysicalObjects) for more explanations.
