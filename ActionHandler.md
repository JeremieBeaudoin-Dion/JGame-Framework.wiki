The ActionHandler recieves ActionEvents from the [InputHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/InputHandler) and sends them to the correct class. 

This can be done in two ways. The one already implemented in the code works with [JavaReflexion](http://www.oracle.com/technetwork/articles/java/javareflection-1536171.html). It could also be done simply with a switch such as this:
'''
handleActionEvents(ActionEvent action) {
    if (action instanceof KeyboardActionUp) {
        camera.goUp();
    } else if ...
}
''' 

The reason the code is done with JavaReflexion is to have a more Object-Oriented approach which is more flexible. 

Moreover, the ActionHandler has an instance of the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler) in order to have access to the [game objects](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/PhysicalObjects). 

see [Actions](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/Actions) for more details