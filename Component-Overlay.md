[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/overlay.png)](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IOverlay.html)

At the very top of the visual pile is the Overlay.  It's the chrome, the border, the panel, the window.  By default the Overlay handles pause, mute and back button functionality.

## Things you should know about Overlay ##

  * [Overlay](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/Overlay.hx) comes ready to run (it's created automatically in the default [Factory](Component-Factory)).
  * The Overlay is always visible.
  * Implements [IOverlay](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IOverlay.html).

## Did you know? ##

  * Additional Overlay buttons can be added by extending [Overlay](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/Overlay.hx) and using [EOverlayButton.SUB\_TYPE](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/EOverlayButton.html).