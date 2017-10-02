### An example of a new Action in Game

Here is an example in order to show just how to create a new action binded to a key. 

Let's say that I want the Player PhysicalObject to reload any time I press the "r" key. First, I would create a new action in the action package:

```
public class ReloadAction implements Action {

    @Override
    public boolean isDoable() {
        return false;
    }

    @Override
    public ActionEvent doAction() throws NoSuchMethodException {
        return null;
    }
}
```

This should indeed implement Action which comes with 2 methods isDoable() and doAction().

Because I want the player to be only able to reload every 30 frames (half a second), I need to create a static variable in order to make sure any time a Reload action is created, it has the same values for the isDoable() method.

```
private static int TIME_LEFT_BEFORE_NEXT_EVENT = 0;
    private static int TIME_BETWEEN_EACH_EVENTS = 30;

    public static void update() {
        TIME_LEFT_BEFORE_NEXT_EVENT -= 1;

        if (TIME_LEFT_BEFORE_NEXT_EVENT < 0) {
            TIME_LEFT_BEFORE_NEXT_EVENT = 0;
        }
    }

    @Override
    public boolean isDoable() {
        return TIME_LEFT_BEFORE_NEXT_EVENT <= 0;
    }

    @Override
    public ActionEvent doAction() throws NoSuchMethodException {
        TIME_LEFT_BEFORE_NEXT_EVENT = TIME_BETWEEN_EACH_EVENTS;

        return null;
    }
```

If we kept the method just like that, nothing would happen when we would call doAction(), but the isDoable() action would keep track of the time between each call to that action.

Now we need to create an ActionEvent in order to make the player Reload when the doAction() method is called.

```
@Override
public ActionEvent doAction() throws NoSuchMethodException {
    TIME_LEFT_BEFORE_NEXT_EVENT = TIME_BETWEEN_EACH_EVENTS;

    return new ActionEvent<Player>(Player.class, Player.class.getMethod("reload"));
}
```

Here we see that it creates an ActionEvent that will invoke the method Player.reload(). 

Now the only thing left to do is implement this Action in the InputHandler and ActionHandler

For the input Handler, we need to add it to the doInput() method so that every time the "r" key is pressed, the Reload action is send to the ActionHandler.

```
public void doInput(GameThread currentGameThread) throws IllegalAccessException, NoSuchMethodException, InvocationTargetException {
	
    if (playerKeyboardInput.isKeyDown(KeyEvent.VK_R)) {
        currentGameThread.doAction(new ReloadAction());		
    }
```

Now, every time the R key would be pressed, a new ReloadAction will be send to the ActionHandler.
Let's set just what the ActionHandler does with that action.


```
protected void handleActionEvent(ActionEvent actionEvent) throws InvocationTargetException, IllegalAccessException, NoSuchMethodException {
        if (actionEvent.getClassValue() == Player.class) {
            actionEvent.doAction(objectHandler.getPlayer());

        }
    }

public void updateAllActions() {
    ReloadAction.update();
}
```

For the ActionEvent to work, it needs a reference to the Player object. In the handlerActionEvent() method, we do just that. We get the current Player object from the ObjectHandler and the ActionEvent does the rest.

The ReloadAction also need to be updated every frame in order to keep track of the frames between each call.

The action is now implemented in the framework. All there is to do is set just what the reload() method in the Player object does.