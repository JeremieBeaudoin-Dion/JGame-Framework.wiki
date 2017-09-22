The actions package contains Action and ActionEvents. 

An Action is an instance send by the InputHandler to the ActionHandler. It represents an input from the user and will return an ActionEvent that will help the ActionHandler to easily influence the game with that action.

Each Action has a static variable that will act as a counter. Every time the method _doAction()_ is called, that counter will be set back to the maximum value, preventing the user from doing too many similar inputs in a set of time. Each Action has its own TIME_BETWEEN_EACH_EVENTS that has to be set up individually (and can be set to zero if an event can be held, for example).

When _doAction()_ is called, an ActionEvent is returned. In order for that ActionEvent to work, the ActionHandler has to give it the proper class instance from the [ObjectHandler](https://github.com/JeremieBeaudoin-Dion/Java-Game-Engine/wiki/ObjectHandler). That can be verified in the ActionHandler by calling the _getClassValue()_ method. Here is an example:

'''
if (actionEvent.getClassValue() == Camera.class){
      actionEvent.doAction(objectHandler.getCamera());
}
'''