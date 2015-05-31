[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/scene.png)](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IScene.html)

One Scene leads to another.  A game is composed from multiple Scenes - e.g.: Intro, Menu, Game, Results etc.  Each Scene contains it's own [Entities](Component-Entity) who's interaction may lead to the scene changing (e.g. if the game is won).

## Things you should know about Scene ##

  * [Scene](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/Scene.hx) comes ready to run - inject [Entities](Component-Entity) into it, or extend as required.
  * A Scene can contain [Entities](Component-Entity).
  * A Scene has a [View](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IView.html), which forms the main visible display underneath the [Overlay](Component-Overlay).
  * When the Scene changes it will trigger a new [ISceneTransition](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/ISceneTransition.html), creating a smooth visual change from one to the next.  The default [Factory](Component-Factory) includes a simple fade [SceneTransition](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/SceneTransition.hx).
  * Implements [IScene](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IScene.html).

## Did you know? ##

  * Each Scene self determines whether the [Overlay](Component-Overlay) displays pause or mute options.