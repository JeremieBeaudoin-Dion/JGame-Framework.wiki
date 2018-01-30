Welcome to the JavaGame-Framework! A sample of code made to simplify the creation of 2d games with java! Here is just how to use this framework. 

First, download all the files and create a new project with the same structure. Only a few classes are needed to make a simple game. The Framework will create the instances according the the ruleset that will be created in the _here packages.

# The _here packages
First and foremost, when using this framework, the only classes that need to be changed are in a _here package. These include the **addResourceLoaderHere** and **addGameObjectsHere**. Any new sub-package can be made but changing the name of these packages is not recommended.

## addResourceLoaderHere
This package contains all the ResourceLoaders and the GameInformation class. These resource loaders are called by the framework and will help with the creation of all game threads, all images or sound that will be used. Let's start with the GameInformation class.

### GameInformation
This contains all the information of the current game: the width and the height of the window, the name of the game, etc. Everything in here is pretty much self-explanatory except maybe for the START_GAME_ID. This here gives the indication to the class Game where to start the actual game. This will be the THREAD_ID of the first window that the player will interact with. Let's look more into this.

### GameThreadID
This is an enumeration of all the THREAD_IDs of the game. A game_thread is an ensemble of actions, objects and inputs with which the player will interact at some time. Each thread will have its own ID, and the different ResourceLoaders will tell the Framework what to do with each. Let's think of these THREADS as different games that don't share any information. Each thread should work on its own. In fact, they are built on a stack, and only one game thread is updated at a point in time. Some example of IDs are "menu", "inAdventure" or "inCombat". 

### Loader
A game thread is constructed from Actions, Music, Sounds and PhysicalObjects. The Framework will call all Loaders in the **addResourceLoaderHere** and get the necessary objects to build the thread. The ActionLoader, MusicLoader, SoundLoader and PhysicalObjectLoader all implement the interface Loader.

`public interface Loader<T> {
    T get(GameThreadID gameThreadID);
}`

This ensures that all of these "Loaders" will return an object related to the GameThreadID. Basically, the constructor of GameThreads will import from all the Loaders the actions, music, sounds and physicalObjects with the method get(). The only parameter is the GameThreadId. So according to the id, each of these loaders should return all the necessary objects. 

### MusicLoader and SoundLoader
From all the Loaders, these are the easier to understand. When get() is called, a Map<String, AudioInputStream> should be returned. You can read more on these AudioInputStreams, but for now, it's only important to understand that they are used to read audio files. So, when get() is called, the Loader binds Strings to AudioInputStream. Basically, the GameThread will store audio or sound according to a String. This will be the ID of each audio file.

But how to make the Thread play the sounds when the game is running? It will be the use of the Actions.

### Action and GameEvent
At any time, if an action is sent to the GameThread, that action will be executed. Let's continue with the audio example. The jGameFramework/CoreAction package contains useful actions that are already defined. To play music, a GameEventPlayMusic can be used. This object only takes a String as an argument for construction. So, to play Music at any point in time, a new GameEventPlayMusic(musicId) can be sent to the GameThreadHandler and the music will play!

Ok, this is really abstract right now. Let's define actions and GameEvents.

There are two kinds of Actions right now: the basic action and the timed action. The basic action only takes a GameEvent as an argument, and will always to it. When an Action (basic action) is sent to the GameThread, it will execute the GameEvent. Let's say we want to make sure the . We can then create an ActionTimed. 

For the GameThread, the GameEvents define which method to call from which class, using a parameter. 




(... still in construction ...)

## addGameTheadCreatorHere
The GameThreadCrator is the most Game-Dependent class. It will instanciate the Width and Height of the screen, the FPS, and all GameThreads. 

A GameThread consists of an ObjectHandler and an ActionHandler. The ObjectHandler is instanciated with every desired PhysicalObject. It will update them and dispose of them if necessary. The ActionHandler handles Actions and sends them to the correct class. 

The GameObject will store these GameThreads in a Stack<>. It will only update() and show on screen the most recent GameThread that was added. 

These concepts are explained more thoroughly in the next paragraphs.

## addGameObjectsHere
Here are stored all useful objects that will be handled in the ObjectHandler. Their image representation and their behaviours should be set in the object itself. If the object is mostly a background or an object that doesn't have a specific behaviour, it should extend PhysicalObjects. Any object that will have a behaviour should extend InteractingPhysicalObject.

### PhysicalObject
PhysicalObjects have basic ObjectProperties (position, width, height, velocity) and the getImageObjects method which returns their representation on screen. The position of the PhysicalObjects is currently set to be different from the position of the images. An object can then have a position according to the game which is independent from the camera, or position of the screen, etc.

The getImageObjects() returns one or many images (or shapes) that are sorted automatically in a TreeSet. When returning these images, they can consider the CameraObject's position or not. Some examples already show this. The getPositionAccordingToCamera() method is very useful to do just that.

They also have the doClick() method. Objects can set up their behaviours when they are clicked by the mouse. If they want to interact with the GAME, they can return a ActionEvent.

The PhysicalObjects can also use the method moveTo() to move at a desired Position. 

If they want to interact with a precise PhysicalObject, they should extend InteractingPhysicalObject instead.

### InteractingPhysicalObject
If an object for example moves in a certain pattern and needs to collide with surrounding objects, it should extend the InteractingPhysicalObject class. 

The first thing to consider is the update() method. This is called every frame and it is where the behaviour should be implemented. The update() method receives as an argument the surrounding objects according to the Vision of the InteractingPhysicalObject. An object with a larger Vision will slow the game down a bit, but could (for instance) shoot at those objects from far away or predict a path easily when deciding where to go.

The update() method can also return PhysicalObjects. This can be ignored (by returning null) or can send multiple new objects to the ObjectHandler (it could return bullets, for example). 

The vision of the InteractingPhysicalObject should be set in the Constructor.

Last but not the least, the dispose() method inherited from the PhysicalObject class is necessary in order to destroy objects that are in game. It should return true whenever they are no longer needed in the game.


## actionOfGamesHere
[ActionExample](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/Action-Example)

The actions of the game are what makes the game dynamic. Two classes are already implemented and do not need to be changed much to work for any game. The example already gives a working actionOfGamesHere package that could be implemented without any change. If one would want a certain key or mouseEvent to create a desired action, this is where to implement it.

This package has two important classes already implemented: InputHandler and ActionHandler. The InputHandler takes any input from the Keyboard or mouse and sends the right information to the ActionHandler. The ActionHandler already implements HandlerOfActions, and the only thing that should be implemented is the updateAllActions() method. In this method, any new Action should be called with the update() method. That's all there is to do here.

The actions package contain the desired actions. These should extend Action in order to work well. 


## addImagesHere

In addImagesHere, any classes that import images from file could be implemented here if desired. In the example, the addImagesHere package only has one class: ImageLoader. There is only one image for the whole example, so many classes were not necessary. 

The ImageLoader implements LoaderOfImages to inherit from a very useful method: toCompatibleImages(BufferedImage image). When loading an image from file, this method should be called to ensure that the BufferedImage is optimised for the computer running the game. This greatly increases performance. 


