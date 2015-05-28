[![](https://raw.githubusercontent.com/hypersurge/awe6/master/docs/images/icons/assets.png)](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IAssetManager.html)

Assets, assets, assets.  Every project has them: graphics, sounds, music, movies, 3D meshes, fonts.  Assets are the external binaries which provide the fluff to the crunch.

The AssetManager provides a (potentially) type safe route to any asset, of any type, for any target.  Therefore it is somewhat abstract, and arguably useless in it's default form.

## Things you should know about Assets ##

  * No two projects are the same.  So it is safe to assume that because assets are concrete, reference to them should be too.
    * Consider extending [AAssetManager](https://github.com/hypersurge/awe6/blob/master/lib/awe6/core/AAssetManager.hx) for your project to include factory methods for each asset - and inject Entities with their required assets from Factory (good).
    * Or cast IKernel.assets in situations as they arise - e.g. [Scene](Component-Scene) or [Entity](Component-Entity) (bad).
    * Or use string keys and identifiers to reference assets at runtime (ugly).
  * Perhaps a good asset manager is also a [Preloader](Component-Preloader) - when creating these concrete implementations consider their union.
  * Implements [IAssetManager](http://htmlpreview.github.io/?https://raw.githubusercontent.com/hypersurge/awe6/api/types/awe6/interfaces/IAssetManager.html).

## Did you know? ##

  * Typed assets (e.g. via Haxe generate intrinsics) allows compile time safe querying of any asset which reduces runtime errors significantly.