Welcome to the JavaGame-Framework! A sample of code made to simplify the creation of 2d games with java! Here is just how to use this framework. 

First, download all the files and create a new project with the same structure. Only a few classes are needed to make a simple game. The Framework will create the instances according to the ruleset that will be created in the _here packages.

# The _here packages
First and foremost, when using this framework, the only classes that need to be changed are in a _here package. These include the **addResourceLoaderHere** and **addGameObjectsHere**. Any new sub-package can be made but changing the name of these packages is not recommended.

## addResourceLoaderHere
This package contains all the ResourceLoaders and the GameInformation class. These resource loaders are called by the framework and will help with the creation of all game threads, all images or sound that will be used. Let's start with the GameInformation class.

### GameInformation
This contains all the information of the current game: the width and the height of the window, the name of the game, etc. Everything in here is pretty much self-explanatory except maybe for the START_GAME_ID. This here gives the indication for the class Game where to start the actual game. This will be the THREAD_ID of the first window that the player will interact with. Let's look more into this.

### GameThreadID
This is an enumeration of all the THREAD_IDs of the game. A game_thread is an ensemble of actions, objects and inputs with which the player will interact at some time. Each thread will have its own ID, and the different ResourceLoaders will tell the Framework what to do with each. Let's think of these THREADS as different games that don't share any information. Each thread should work on its own. In fact, they are built on a stack, and only one game thread is updated at a point in time. Some example of IDs are "menu", "in Adventure" or "in Combat". 

### Loader
A game thread is constructed from Actions, Music, Sounds and PhysicalObjects. The Framework will call all Loaders in the **addResourceLoaderHere** and get the necessary objects to build the thread. The ActionLoader, MusicLoader, SoundLoader and PhysicalObjectLoader all implement the interface Loader.

```
public interface Loader<T> {
    T get(GameThreadID gameThreadID);
}
```

This ensures that all of these "Loaders" will return an object related to the GameThreadID. Basically, the constructor of GameThreads will import from all the Loaders the actions, music, sounds and physicalObjects with the method get(). The only parameter is the GameThreadId. So according to the id, each of these loaders should return all the necessary objects. 

### MusicLoader and SoundLoader
From all the Loaders, these are the easier to understand. When get() is called, a Map<String, AudioInputStream> should be returned. You can read more on these AudioInputStreams, but for now, it's only important to understand that they are used to read audio files. So, when get() is called, the Loader binds Strings to AudioInputStream. Basically, the GameThread will store audio or sound according to a String. This will be the ID of each audio file.

But how to make the Thread play the sounds when the game is running? It will be the use of the Actions.

### Action and GameEvent
The Actions of the game are what makes the game dynamic. At any time, if an action is sent to the GameThread, that action will be executed. Let's continue with the audio example. The jGameFramework/CoreAction package contains useful actions that are already defined. To play music, a GameEventPlayMusic can be used. This object only takes a String as an argument for construction. So, to play Music at any point in time, a new GameEventPlayMusic(musicId) can be sent to the GameThreadHandler and the music will play!

Ok, this is really abstract right now. Let's define actions and GameEvents.

There are two kinds of Actions right now: the basic action and the timed action. The basic action only takes a GameEvent as an argument, and will always to it. When an Action (basic action) is sent to the GameThread, it will execute the GameEvent. Let's say we want to make sure that a sound does not get repeated more than once per 10 milliseconds. We can then create an ActionTimed with the same GameEvent, but a value of 10 for timeBetweenEachEvents. 

For the GameThread, the GameEvents define which method to call from which class, using a parameter. Let's look at the GameEventPlayMusic.

```
public GameEventPlayMusic(String musicID) {
    super(GameThreadHandler.class, getPlaySoundMethod(), musicID);
}

private static Method getPlayMusicMethod(){
    try {
        return GameThreadHandler.class.getMethod("playMusic", String.class);
    } catch (NoSuchMethodException e) {
        throw new ActionInvocationException("playMusic", GameThreadHandler.class, e.getMessage());
    }
} 
```

The super() GameEvent class handles all the details of calling the right method from the right class, all there is to do, is define which method from which class will do our desired action. Here, we only need to call the "playMusic()" method from the GameThreadHandler.class. This getPlayMusicMethod() does the trick. Note that the NoSuchMethodException must be handled. Here, we throw an ActionInvocationException(), a more descriptive exception for the programmer who might have misspelt the method. 

A third argument is given in the constructor: String musicID. This is the identification of the "music" the action should play. So, if we want to create an action which would play the "main title" of the game, we would instantiate an object like this:

```
Action playMainTitle = new Action(new GameEventPlayMusic("main title"));
```

There are other really useful GameEvents already made in the jGameFramework/CoreAction package such as the GameThreadEventLoad or GameThreadEventSave which helps with saving or loading games.

But where exactly should we put these Actions to give to the GameThreadHandler? There are two ways, which depends on when exactly this action is created.

### ActionLoader
The ActionLoader is the Loader for all actions that are a result of PLAYER_INPUT. If the player presses a button or the mouse, this is where to define the behaviours of the game according to these inputs. Let's continue with our PlaySound example. Because the ActionLoader is a "Loader" it will have the method get(GameThreadID). The current implementation of the ActionLoader returns an InputActionKeyMap, which simplifies the use of the keyboard and the mouse.

So, let's say we want to play a sound everytime the player presses the letter "P" when in the menu. First, we would need to define the GameThreadID: "Menu". Then, when get("Menu") is called, we will return the right InputActionKeyMap. Our get method could like something like this:

```
public InputActionKeyMap get(GameThreadID gameThreadID){

    switch (gameThreadID){
        case Menu:
            return getMenu();
    }

    throw new IllegalArgumentException("The GameThreadID: " + gameThreadID + " is not implemented.");
}
```

Now, we only need to implement this getMenu() method. 

```
private InputActionKeyMap getMenu(){
    HashMap<Integer, Action> actionReleaseMap = new HashMap<>();

    try {
        // when P is released, play the sound
        actionPressedMap.put(KeyEvent.VK_P, new Action(new GameEventPlaySound("sound")));

    } catch (NoSuchMethodException e) {
        e.printStackTrace();
    }

    return new InputActionKeyMap(actionPressedMap, null, null, null);
}
```

So, this InputActionKeyMap takes 4 Maps as arguments: KeyboardPressed, KeyboardReleased, MousePressed and MouseReleased. For our example, we used the KeyboardPressed map (when a key is pressed) for the InputActionKeyMap. We defined our action with the KeyEvent.VK_P (which means the "P" key) and put it on the map. Therefore, every time this key is pressed, our sound will be played.

The same can be done for mouse clicks, objects moving and etc. Do take the time to look at the example already implemented in the Framework. 


# A little pause
From now on, we can talk about the core concepts of this Framework. Every detail of how the sounds are played, how the game is saved, how the game reacts to keys being pressed is already handled by the framework. This simplifies the code greatly! So the programmer only needs to define WHAT is being done, not HOW. This is why these Loaders are so important: they define just WHAT is.

Well... We are almost done!The only thing left to define is the PhysicalObject. And, by extension, the PhysicalObjectLoader.

## PhysicalObject
A PhysicalObject is any object in the game that will have some behaviour in the game. These can be buttons, enemies, a background, the camera, etc. 

Now, there are a lot of useful methods already implemented to help with, for example, collisions of objects, but let's focus first on how to use them.

### super()
Do note that a physical object is abstract. We must create our own classes and define their behaviours. When creating a child of a PhysicalObject, we only need to give 2 arguments: a "BoundingArea" and a boolean. 

Boolean "isObstacle": Defines if other objects can pass through this one. This can be set to false for text or animated effects that do not need collision, but most objects will have a value of TRUE here.

BoundingArea: The BoundingArea will define the shape of the object, as well as its position. To create a "BoundingArea", we only need to provide a shape, or (int x, int y, int width, int height). 

### Defining the PhysicalObject
A PhysicalObject must implement these 3 methods:
```
public abstract List<GameEvent> getAction();
public abstract boolean dispose();
public abstract TreeSet<Displayable> getImageObjects(Position cameraPosition, ImageLoader imageLoader);
```

### getAction()
This is where the objects can interact with the rest of the game! If we don't want our object to do anything particular, we could simply return null. But let's say we have a player who, when walking, makes a sound. We could have the following getAction() method:

```
public List<GameEvent> getAction() {
    List<GameEvent> allEventsToTrigger = new LinkedList<>();

    if (isWalking)
    allEventsToTrigger.add(new GameEventPlaySound("walking")); 

    return allEventsToTrigger;
}
```

This could be used for pretty much anything but is mostly used to play sound, save game, or trigger a new Thread. For, let's say, doing damage to other objects, there is a more direct way to do so.

### dispose()
This method should return true if the object should be disposed (or destroyed). Warning! This cannot be undone! A replacement object can be created though.

### getImageObjects()
This method returns the visual representation of the PhysicalObject for the game to show. The JGameFramework helps with the display of images or shapes with the class Displayable.


### About the ImageLoader
The ImageLoader implements LoaderOfImages to inherit from a very useful method: toCompatibleImages(BufferedImage image). When loading an image from a file, this method should be called to ensure that the BufferedImage is optimized for the computer running the game. This greatly increases performance. 



(... still in construction ...)

# Depreciated!
There has been some major changes recently to simplify the use of the framework. This section is about to be reworked.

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