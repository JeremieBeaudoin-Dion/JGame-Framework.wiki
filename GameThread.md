The game consists of many GameThreads which are stored in a stack. Only the GameThread on top of the stack is updated(). Once a GameThread it pop() (with, for example, a GameThreadEventQuit()) the game comes back to the last GameThread.

The GameThread stores an [ActionHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ActionHandler), an [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler) and an [InputHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/InputHandler).
