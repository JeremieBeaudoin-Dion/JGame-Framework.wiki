The KeyHandler is in charge of all input from the user with the Keyboard. All the values of the Keyboard is stored in an array of boolean with each index a representing the keycode of each keys. 

To know if a certain key is pressed, the method _isKeyDown(KeyEvent)_ can be called. This class is pretty straight forward and does not need to be modified. To get all input from the user and change the game accordingly, see the class [InputHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/InputHandler) and [ActionHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ActionHandler).

The KeyHandler extends [KeyListener](https://docs.oracle.com/javase/7/docs/api/java/awt/event/KeyListener.html) in order to get that information.