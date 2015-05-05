## A Note on Caching

By default, all TransformVector3Tweens are cached. These are far and away the most commonly used tweens so there is no good reason not to cache them. Caching for other tween types can be configured in the ZestKit class. There are several ZestKit.cache* bool fields that you can just flip to true and caching will occur automatically. One thing to note is that caching occurs only when you use the ZK extension methods. If you are manually creating your tweens it is up to you to pull from the cache. Fetching an item from the cache is done via the following (using FloatTween as an example): ```QuickCache<FloatTween>.pop()```


### Nobody Knows Your Game Better Than You!

ZestKit has a ton of flexibility baked in but when it comes down to it you know your game best. If you are going to be doing a huge amount of tweens it is recommended to enable caching for the tween types that you will be using heavily. In addition, you can warm the caches to avoid creating any objects at runtime.

Lets look at an example. If your game will be doing a ton of Vector2 and Color tweens you can easily prepare for the load. We did some profiling and we know that there will often be 15 simultaneous tweens of each type going on. Just call the following code sometime before you start tweening. You can of course adjust the types that are cached but we will stick to Vector2 and Color for this example.

```
ZestKit.cacheVector2Tweens = true;
ZestKit.cacheColorTweens = true;
QuickCache<Vector2Tween>.warmCache( 15 );
QuickCache<ColorTween>.warmCache( 15 );
```