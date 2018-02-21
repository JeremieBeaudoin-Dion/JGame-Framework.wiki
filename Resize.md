In this version, the new GameThreadEventResize was added and a new RESIZABLE boolean in GameInformation. The goal here was to let JGame-Framework handle all the resizing of the game from the JFrame to the PhysicalObjects.

## GameInformation
A new boolean was added to GameInformation

`public static final boolean RESIZABLE = true;`

When true, this will make the game window fully resizable, and every PhysicalObject will be resized accordingly. This is very useful for simple games such as Chess, Tetris or Onitama. Otherwise, it is not recommended when there are too many moving pieces because this can move the objects unexpectedly on the screen.

## GameThreadEventResize 
Using this GameEvent in an action will change the size of the screen and call the resize() method on all PhysicalObjects as well. If the size of these objects should not change, override the resize method on these objects:

```
@Override
public void resize(Position lastScreenSize, Position newScreenSize) {
    // do nothing
}
```