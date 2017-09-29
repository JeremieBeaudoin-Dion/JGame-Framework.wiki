# The _here packages

First and foremost, when using this framework, the only classes that need to be changed are in a _Here package. These include the **actionOfGameHere**, **addGameObjectsHere**, **addGameThreadCreatorHere** and **addImagesHere**. These packages can be changed; they are mostly meant to give some direction when using the framework for the first time.

Any change of a class in one of the 4 core packages (core, coreActions, images or physicalObjects), is unnecessary.

## addGameTheadCreatorHere
The GameThreadCrator is the most Game-Dependent class. It will instanciate the Width and Height of the screen, the FPS, and all GameThreads. 

A GameThread consists of an ObjectHandler and an ActionHandler. The ObjectHandler is instanciated with every desired PhysicalObject. It will update them and dispose of them if necessary. The ActionHandler handles Actions and sends them to the correct class. 

The GameObject will store these GameThreads in a Stack<>. It will only update() and show on screen the most recent GameThread that was added. 

These concepts are explained more thoroughly in the next paragraphs.

## addGameObjectsHere
Here are stored all useful objects that will be handled in the ObjectHandler. Their image representation and their behaviours should be set in the PhysicalObject itself. If the object is mostly a background or an object that doesn't have a specific behaviour, it should extend PhysicalObjects. Any object that will have a behaviour should extend InteractingPhysicalObject.

### PhysicalObject
PhysicalObjects have basic ObjectProprieties (position, width, height) and the getImageObjects method which returns their representation on screen. It can be one or many images (or shapes) that are sorted automatically in a TreeSet. When returning these images, they can consider the CameraObject's position or not. Some examples already show this.

They also have the doClick() method. Objects can set up their behaviours when they are clicked by the mouse. If they want to interract with the GAME, they can return a ActionEvent. 

If they want to interract with a precise PhysicalObject, they should extend InteractionPhysicalObject instead.


## AddImagesHere


## ActionOfGamesHere

