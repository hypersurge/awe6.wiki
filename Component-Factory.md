[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/factory.png)](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IFactory.html)

The Factory creates and populates the [Kernel](Component-Kernel), all managers and provides answers to runtime configuration requests (like where to go next, or what font a title should be).

## Things you should know about Factory ##

  * [AFactory](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/AFactory.hx) contains almost everything you need out of the tin.  Extend this class, override a few methods and you're running!
  * AFactory takes configuration data (e.g. string, XML etc) and a native application node (e.g. DisplayObject) and builds everything from there using a template pattern.
  * Implements [IFactory](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IFactory.html).

## Did you know? ##

  * `isDecached` can be set false to force reloading of runtime loaded assets - great for testing on network deployments.