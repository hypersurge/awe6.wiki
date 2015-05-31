[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/preloader.png)](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IPreloader.html)

All runtime loaded assets must be loaded (at runtime!), the Preloader does this, displays visual updates and proceeds to the next stage in initialisation once completed.

## Things you should know about Preloader ##

  * [APreloader](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/APreloader.hx) comes ready to run (it's created automatically in the default [Factory](Component-Factory)).
  * Preloader automatically loads in assets defined in the config XML file: settings.assets.url1...
  * Any assets used before the Preloader has completed must be compiled into the root application (as they are not yet available).
  * Implements [IPreloader](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IPreloader.html).

## Did you know? ##

  * The default Flash Preloader registers Fonts automatically.