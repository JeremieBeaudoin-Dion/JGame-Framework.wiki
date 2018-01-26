The Java-Game-Engine contains classes and packages useful when creating a new Java Game. It is very easy to use and has many examples already to show just how to use it. 

A basic knowledge of Object Oriented programming and of the Java language is necessary in order to use this framework. See [HowToUse](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/How-to-use) for explanations and examples.

For more information on how it was made, here are links to the packages that compose the framework.

## Packages

### [core](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/Core)
Contains the main method, the game loop and all Handlers associated with the other packages

### [coreActions](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/Actions)
Contains actions and gameThreads

### [display](https://github.com/JeremieBeaudoin-Dion/JGame-Framework/wiki/Display)
Contains all images or shapes to be put on screen

### [physicalObjects](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/PhysicalObjects)
Contains definitions for all objects physically present in the game. (Has collision, a position, etc.)

### collections
Contains KeyMaps; useful implementations of the Java.Map that ensures that certain methods that would
be destructive for the game are not used (example: clear())

### exceptions
Contains a few exceptions used by the core classes that extends RuntimeExceptions. This simplifies
the code and is more descriptive.