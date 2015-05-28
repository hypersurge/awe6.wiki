![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/awe6.png)

`awe6` is `game` inverted.

Its purpose is to create a scalable, flexible and approachable tool to assist in the rapid development of [quality games](DeveloperGallery.md).  What [types of game](GameGenres.md), and for what type of platform are intentionally undefined to embrace extensibility.

[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/gamesThumbs.jpg)](DeveloperGallery)

## What's The "Big Idea"? ##

This framework adopts an entity component approach (rather than a deep heirarchy structure).  For merits of such an approach please read Britt L Hannah's http://devmaster.net/posts/2820/object-oriented-game-design or our [recommended reading list](ReadingList).  In short: boundaries removed.  More benefits can be [found here](DeveloperBenefits).

All components are created using factory methods, and each component provides further methods to allow injection of child components.  Thus an inversion of control is achieved: a Factory populates components based on starting state (configuration) and subsequent controllers defined within those components (reacting to user input).  A new "game" is defined by a new configuration.  Therefore reuse of modular code is achieved.  Crucially, automated reuse of modular code becomes possible - including runtime adaptation.

The [interface](API) has been designed to encourage entities to extend existing libraries whenever possible - awe6 is a framework rather than a games development kit so (with the exception of the [batteries included](ProjectObjectives#Batteries_included)) should normally be considered a facade or the "cement between the bricks".

The framework is [open source](http://www.opensource.org/licenses/mit-license.php), while the option for proprietary components is unrestricted.  The adoption and upgrade rates of the framework is benefited by a permissive license, thus expanding the market opportunity for commercial components.

## Batteries Included ##

High level concepts must be balanced by deployable practical tools.  So this framework comes "ready to run" with a shallow heirarchy providing easy access to frequently required services (e.g. user input, assets and audio).  The heirarchy and associated concepts are:

![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/awe6Overview.png)

<img src="https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/awe6Overview.png" width="600" height="600" border="0" alt="awe6 overview" usemap="#awe6Overview" />

<map name="awe6Overview">
<area shape="rect" coords="260,11,352,115" href="https://github.com/hypersurge/awe6/wiki/ComponentFactory" target="_top" alt="Factory" title="Factory"    />
<area shape="rect" coords="103,41,195,145" href="https://github.com/hypersurge/awe6/wiki/ComponentOverlay" target="_top" alt="Overlay" title="Overlay"    />
<area shape="rect" coords="404,43,496,147" href="https://github.com/hypersurge/awe6/wiki/ComponentPreloader" target="_top" alt="Preloader" title="Preloader"    />
<area shape="rect" coords="33,126,125,230" href="https://github.com/hypersurge/awe6/wiki/ComponentInputs" target="_top" alt="Inputs" title="Inputs"    />
<area shape="rect" coords="469,123,561,227" href="https://github.com/hypersurge/awe6/wiki/ComponentAssets" target="_top" alt="Assets" title="Assets"    />
<area shape="rect" coords="103,208,195,312" href="https://github.com/hypersurge/awe6/wiki/ComponentAudio" target="_top" alt="Audio" title="Audio"    />
<area shape="rect" coords="403,212,495,316" href="https://github.com/hypersurge/awe6/wiki/ComponentSession" target="_top" alt="Session" title="Session"    />
<area shape="rect" coords="231,234,368,338" href="https://github.com/hypersurge/awe6/wiki/ComponentScene" target="_top" alt="Scene" title="Scene"    />
<area shape="rect" coords="111,374,486,478" href="https://github.com/hypersurge/awe6/wiki/ComponentEntity" target="_top" alt="Entity" title="Entity"    />
<area shape="rect" coords="251,478,349,570" href="https://github.com/hypersurge/awe6/wiki/ComponentMessages" target="_top" alt="Messages" title="Messages"    />
<area shape="rect" coords="208,140,383,232" href="https://github.com/hypersurge/awe6/wiki/ComponentKernel" target="_top" alt="Kernel" title="Kernel"    />
</map>


  * [Factory](ComponentFactory): creates all subsequent components based on configuration.
  * [Kernel](ComponentKernel): handles updates and services.  The "main loop" in gaming terms.
    * [Preloader](ComponentPreloader): loads initial resources.
    * [Assets](ComponentAssets): handles access to resources.
    * [Session](ComponentSession): maintains and arbitrates state.
    * [Audio](ComponentAudio): handles multi-channel music and sounds.
    * [Inputs](ComponentInputs): handles UI input: keyboard, mouse, other virtual devices.
    * [Overlay](ComponentOverlay): provides application chrome (including: exit, pause, mute controllers) and view.
    * [Scenes](ComponentScene): state machine for collections of active Entities.
      * [Entities](ComponentEntity): Tree of related and non related components, highly versatile in their purpose.  Additional heirarchy is determined by Factory or Entity design.

The framework uses synchronous state throughout all default components.  So the game could be serialised, paused, rewound or double timed.

## Platform Independence ##

The independent casual game developer / small team represents the target user of awe6.  Currently the primary targets for casual games are the web via HTML5 or Flash / SWF and mobile via HTML5 or Flash / AIR.

The Next Big Thing comes along too often to develop specifically for it.  Therefore awe6 is a collection of declarative interfaces, intended to be platform agnostic.  For practical purposes there is a working implementation targeting today's Big Things (HTML5, SWF, Android, iOS).

![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/platformLogos.png)

### Approach ###

  1. Cross platform interfaces defining top level game functionality. All public signatures are platform agnostic.
  1. [Haxe](http://www.haxe.org) implementation of all model and controller functionality.  All code runs on supported haxe targets (swf, js, cpp).
  1. Platform specific implementation of view and input functionality using custom driver packages (flash, openFL, createJS are included).