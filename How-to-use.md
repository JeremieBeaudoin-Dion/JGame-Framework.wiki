## PhysicalObjects and ImageObjects

The classes to add will mostly be in PhysicalObjects and ImageObjets. Here you can create all useful objects that will be in the game and set their behaviours. If the object is mostly a background or an object that doesn't have a specific behaviour, it should extend PhysicalObjects. Any object that will have a behaviour should extend InteractingPhysicalObject.

# InteractingPhysicalObject
Every frame, update() will be called on these objects. This is where their behaviours are set. A tree of every other objects in its range of vision will be send in update() for that specific object to interact with.

# getImageObjects()
For every PhysicalObject, they should return 1 or many ImageObjects which will be their representation on screen. ImageHandler and ObjectHandler will take care of putting them on screen.

## InputHandler.doInput()
Here any Keyboard or Mouse input should return the appropriate Actions

For everyone of these actions, the ActionEvent should be specified (which method of which class should be called by ActionHandler.

## Instanciate ObjectHandler
There are many ways to instanciate ObjectHandler. Game in core will instanciate one or many ObjectHandlers. The important thing to set up are which objects are to be in which ObjectHandler.

