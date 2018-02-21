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

    // when P is released, play the sound
    actionPressedMap.put(KeyEvent.VK_P, new Action(new GameEventPlaySound("sound")));

    return new InputActionKeyMap(actionPressedMap, null, null, null);
}
```

So, this InputActionKeyMap takes 4 Maps as arguments: KeyboardPressed, KeyboardReleased, MousePressed and MouseReleased. For our example, we used the KeyboardPressed map (when a key is pressed) for the InputActionKeyMap. We defined our action with the KeyEvent.VK_P (which means the "P" key) and put it on the map. Therefore, every time this key is pressed, our sound will be played.

The same can be done for mouse clicks, objects moving and etc. Do take the time to look at the example already implemented in the Framework. 

The ActionMapHelper provides very useful implementations of such methods. Calling the getAllMouseReleaseActions() for examples returns an InputActionKeyMap with the left and right click already implemented.


# A little pause
From now on, we can talk about the core concepts of this Framework. Every detail of how the sounds are played, how the game is saved, how the game reacts to keys being pressed is already handled by the framework. This simplifies the code greatly! So the programmer only needs to define WHAT is being done, not HOW. This is why these Loaders are so important: they define just WHAT is.

Well... We are almost done!The only thing left to define is the PhysicalObject. And, by extension, the PhysicalObjectLoader.

## PhysicalObject
A PhysicalObject is any object in the game that will have some behaviour in the game. These can be buttons, enemies, a background, the camera, etc. 

Now, there are a lot of useful methods already implemented to help with, for example, collisions of objects, but let's focus first on how to use them.

### super()
Do note that a physical object is abstract. We must create our own classes and define their behaviours. When creating a child of a PhysicalObject, we only need to give 2 arguments: a "BoundingArea" and a boolean. 

Boolean "isObstacle": Defines if other objects can pass through this one as well as if this object can pass through others. This can be set to false for text or animated effects that do not need collision, but most objects will have a value of TRUE here.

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

A Displayable can be a shape, an image or a text. They are pretty self-explanatory; it needs a position on the screen and a Depth. The Depth is an enumeration with 3 current values: background, foreground and floating. The Displayables will be shown on screen using this order.

Because these Displayables can have a different position from the PhysicalObject, we can have a game that is as big or as small as we want, and a Camera that moves to display these objects. More details will be given about the camera later, but do note that the getImageObjects() method provides the Position of the current Camera as well as the ImageLoader.

The PhysicalObject can ignore this camera (if it is, for example, a UI element) or return the value of the images according to that position. There are multiple useful methods already implemented in PhysicalObject to help with this, such as:

```Position getPositionAccordingToCamera(Position cameraPosition) ```

or

```BoundingArea getAreaAccordingToCamera(cameraPosition)```

If the PhysicalObject is represented by a shape already provided in the super(BoundingArea), the second method is really useful. If the PhysicalObject is otherwise represented by an image, the first one can be used.

The Example_Wall object already implemented shows a very easy to return an image that is its direct representation on the screen according to the Camera.

```
public TreeSet<Displayable> getImageObjects(Position cameraPosition, ImageLoader imageLoader) {
    TreeSet<Displayable> screenRepresentation = new TreeSet<>();

    screenRepresentation.add(new DisplayableShapeOutline(Displayable.Depth.FOREGROUND,
            getAreaAccordingToCamera(cameraPosition), color));

    return screenRepresentation;
}
```

Note that this method can be defined to return many Displayables who do not need to be the exact value of the BoundingArea. It is mostly useful to have a BoundingArea which is the same as the object for collisions, but sky is the limit here. (If a character has a cape that does not count in its physical shape, that should not collide with walls, for example, or if text needs to be added to an object).

### Representing PhysicalObjects with images
Another interesting thing about the getImageObjects() is the fact that it provides the ImageLoader. This might seem counter-intuitive, but in order to "Save" and "Load" the game efficiently the images cannot be written on a file. The PhysicalObjects cannot then have themselves the reference to their image representation but can get them from the ImageLoader every frame.

This ImageLoader then should return the desired images with any key designed by the programmer. An Enum can be create for more robustness of the code. Here is an example of a getImageObject() with an image:

```
public TreeSet<Displayable> getImageObjects(Position cameraPosition, ImageLoader imageLoader) {
    TreeSet<Displayable> myImageRepresentation = new TreeSet<>();

    Position positionOnScreen = getPositionAccordingToCamera(cameraPosition);

    Image myImage = imageLoader.getImageExample();

    myImageRepresentation.add(new DisplayableImage(positionOnScreen, Displayable.Depth.BACKGROUND, myImage));

    return myImageRepresentation;
}
```

Once again, many shapes or texts can be added to this representation. They only need to be 

### About the ImageLoader
The ImageLoader implements LoaderOfImages to inherit from a very useful method: toCompatibleImages(BufferedImage image). When loading an image from a file, this method should be called to ensure that the BufferedImage is optimized for the computer running the game. This greatly increases performance. 

The getImage() methods are up to the programmer. This class is very flexible but needs to be provided to the Framework for it to work.

### Back to the PhysicalObjectLoader
This Loader is very close to any other Loader but needs to provide the Camera. If there is no need for a Camera, the CameraStill implementation can simply be provided in the getCamera() method. In the example, there are different cameras depending on the ThreadId to show the difference between the two. A menu doesn't really need a moving camera, for example.  

In the example, there is a Player PhysicalObject. This example shows just how easy it is to have objects which are shared by GameThreads.

## More complex PhysicalObjects
The previous sections cover all the basics of the JGameEngine. This how-to guide will show some other implementations of the PhysicalObject, which helps with moving them, updating them, etc. 

Do note that these implementations are not mandatory, but very useful. 

### MouseInteractingPhysicalObject
If any objects need to be "clicked on" this Interface ensures that all the necessary methods are implemented when the object is clicked. 

```
public void doLeftMouseReleased(Position mousePositionCollidingWithObject);
public void doLeftMousePressed(Position mousePositionCollidingWithObject);
public void doRightMouseReleased(Position mousePositionCollidingWithObject);
public void doRightMousePressed(Position mousePositionCollidingWithObject);
```

All the mouse position and clicking is already in the Framework. The only thing that needs to be implemented is what the PhysicalObject should when the mouse clicks it or releases while hovering over it.

The Example_Button shows what to do when a button makes a switch between GameThreads:

```
@Override
public void doLeftMouseReleased(Position mousePositionCollidingWithObject) {
    actionToDo = new GameThreadEventNew(GameThreadID.Level1);
}
```

### PhysicalObjectUpdating
Every frame, the method update() will be called on all PhysicalObjectUpdating. This is very useful to create animated objects or a trap which is activated every few frames. As seen in the documentation:

```
 * A type of physical object that will interact with its
 * surroundings.
 *
 * This particular PhysicalObject has vision of its surroundings
 *
 * The deltaValue is how fast the current frame is going in
 * comparison with the desired FPS. To be precise, every
 * variable that is made in time should be multiplied by the
 * deltaValue
```

We can see that this update() method provides every PhysicalObject that is within the vision of the PhysicalObjectUpdating. There are 2 current implementations of Vision; a circle and a square. The vision is an area which represents what object this one should interact with. The minimum useful vision should not be smaller than the object itself.

See the Example_Trap for an example of an object which kills the Player when it touches the trap. And the CameraFollowingPlayer only needs to update its location every time update() is called to keep the player at the center of the screen!

### PhysicalObjectMoving
This is a useful implementation of methods which help with moving object. This can be customized by creating a custom Velocity object. 

This object implements the PhysicalObjectUpdating, so it has that update() method. Plus, this object should provide a Velocity; a definition of what the object should do, if a direction has been added to the MovingOrders.

The Player object is a good example of the implementation of PhysicalObjectMoving. As it is, the ActionLoader binds the arrow keys to "add" or "remove" moving orders. That is the only bit of code needed for the player to move and for all the collisions with the Example_Wall.

```
// When pushed, the actions are done
Action playerGoingUp = new Action(new GameEvent<>(Player.class, Player.class.getMethod("addToMovingOrders", 
                                  Velocity.Direction.class), Velocity.Direction.UP));
actionPushMap.put(KeyEvent.VK_UP, playerGoingUp);

// When released, the actions are removed.
Action playerNotUp = new Action(new GameEvent<>(Player.class, Player.class.getMethod("removeToMovingOrders", 
                                Velocity.Direction.class), Velocity.Direction.UP));
actionReleaseMap.put(KeyEvent.VK_UP, playerNotUp);
```

## The end
Well, here we are! This is all the bit of code needed to use the Framework. A lot of things are done in the background, just focus on WHAT is being done, not HOW. 

I am currently working on a full game using this Framework. I hope this will provide more examples of how to use it to its full potential. I will also implement more visions and velocities in the future to help with creating more diverse gameplay.