The actions package contains Action and ActionEvents. 

An Action is an instance send by the InputHandler to the ActionHandler. It represents an input from the user and will return an ActionEvent that will help the ActionHandler to easily influence the game with that action.

Actions are defined with the _getAction()_ method. When it is called, an ActionEvent is returned. In order for that ActionEvent to work, the ActionHandler has to give it the proper class instance from the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler). That can be verified in the ActionHandler by calling the _getClassValue()_ method. Here is an example:

'''
if (actionEvent.getClassValue() == Camera.class){
      actionEvent.doAction(objectHandler.getCamera());
}
'''

## ActionTimed
There is a child of Action called ActionTimed which has a variable that will act as a timer. Every time the method _doAction()_ is called, that timer will be set back to the current time, preventing the user from doing too many similar inputs in a set of time. That time is set up in the Constructor as timeBetweenEachEvents (in milliseconds).

If the timer is not done or the action cannot be called, the method _isDoable()_ will return false.

