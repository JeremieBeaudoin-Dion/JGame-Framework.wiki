The InputHandler uses instances of MouseHandler and KeyHandler to get input from the user and then send the correct action to the ActionHandler.

Every frame, the method _doInput()_ should be called. Here the InputHandler will verify if any specific key is pressed and then send it to [ActionHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ActionHandler) in the form of an [Action](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/Actions).

The [ImageHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ImageHandler) is important in InputHandler to get the precise position of the Mouse on the screen. It is useful when creating a MouseAction.