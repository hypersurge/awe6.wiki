[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/inputs.png)](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IInputManager.html)

User input comes in many forms, and this component handles them and provides an easy unified interface to their state: mouse, keyboard, virtual joypad.

## Things you should know about Inputs ##

  * [InputManager](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/InputManager.hx) comes ready to run with working implementations for Mouse, Keyboard and virtual Joypads (including touch).
  * Inputs are state based, rather than event based - so code queries the current state of a button, key, position etc.  Use [Trigger](https://github.com/hypersurge/awe6/blob/master/lib/awe6/extras/Trigger.hx) + [Messages](Component-Messages) if you want to "listen" to a signal independently.
  * Implements [IInputManager](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IInputManager.html).

## Did you know? ##

  * Unlimited virtual Joypads can be created and run concurrently - e.g. for multiplayer games.