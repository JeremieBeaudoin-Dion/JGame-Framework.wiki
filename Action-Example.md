### An example of a new Action in Game

Here is an example in order to show just how to create a new action binded to a key. Let's say that I want the Player PhysicalObject to reload any time I press the "r" key. First, I would create a new action in the action package:

'''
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
'''

This should indeed implement Action which comes with 2 methods isDoable() and doAction().

Because I want the player to be only able to reload every 30 frames (half a second), I need to create a static variable in order to make sure any time a Reload action is created, it has the same values for the isDoable() method.

'''
private static int TIME_LEFT_BEFORE_NEXT_EVENT = 0;
    private static int TIME_BETWEEN_EACH_EVENTS = 0;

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
'''

If we kept the method just like that, nothing would happen when we would call doAction(), but the isDoable() action would

