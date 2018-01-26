The Game class contains the main method of the game and runs 
the method _run_ in a loop. This version of the Game class
is a TimerTask, which is a simple way to ensure a stable fps.

The Game class takes all of the core information from the
GameInformation class like FPS, the width and height of the
window, etc.

The game loop is the main focus of this class and works mostly
like this:

```
update();
if (game is not running) {
    exit thread;
}
ensureStableFps();
```