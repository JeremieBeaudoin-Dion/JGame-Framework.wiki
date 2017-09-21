The Game class contains the main method of the game and runs 
the method _run_ in a loop. This version of the Game class
is a TimerTask, which is a simple way to ensure a stable fps.

The Game class also has all the basic attributes of the game,
such as its name, the width and height of the window, and 
all possible gameStates.

The gameStates are all different states the game can be in
(ex: Main_Menu, Player_Creation, etc.) and are stored in
a stack. They can affect how the game works in other different
_handlers_ or not, depending on the implementation.

The game loop is the main focus of this class and works mostly
like this:

```
inputHandler.doInput();
imageHandler.update(objectHandler.get());
if (game is not running) {
    exit thread;
}
```

As so, the inputHandler takes any input from the user and then
calls the actionHandler if necessary.

The [ImageHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ImageHandler-Class)updates the frame of the game and _gets()_ all objects to show on screen from the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler).

These concepts are explained more in detail in each _handler_.