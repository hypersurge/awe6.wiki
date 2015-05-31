[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/messages.png)](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IMessageManager.html)

Entities can communicate directly using invoker methods or indirectly via observer pattern using Messages.  Messages are synchronous, typed signals which some developers may find useful.

## Things you should know about Messages ##

  * [MessageManager](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/MessageManager.hx) comes ready to run (it's automatically composed in [Kernel](Component-Kernel)).
  * Any [Entity](Component-Entity) can subscribe to messages from any other Entity (or type of Entity).
  * Messages can be anything, from simple strings to complex types.  Handlers are type safe.
  * Messages are rarely needed as they can be unreliable.  Use [Triggers](https://github.com/hypersurge/awe6/blob/master/lib/awe6/extras/Trigger.hx) instead.
  * Implements [IMessageManager](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IMessageManager.html).

## Did you know? ##

  * Messages can bubble up, down, or across the entire [Scene](Component-Scene), and even automatically self unsubscribe on send.