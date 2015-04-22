ZestKit borrows the GoKit spline system for animating along a spline. It includes a handy visual editor and it can handle straight line, cubic bezier, quadratic bezier and catmull rom splines. The visual editor lets you save out a .asset file with the spline details so that it can be loaded up when needed. Lets check out a couple examples:

```csharp
// we first need some points to move through
var points = new Vector3[] { new Vector3( 0, 0, 0 ), new Vector3( 5, 5, 0 ), new Vector3( 0, 0, 0 ), new Vector3( -10, 0, 0 ) };
// create a new Spline with the points and optionally close the path
var spline = new Spline( points );
spline.closePath();

// setup the tween just like we would any other tween and set it running
var splineTween = new SplineTween( transform, spline, 5f, true );
splineTween.setDelay( 0.5f )
	.setEaseType( EaseType.CubicInOut )
	.start();
```


Taking the same example above but loading the spline from one created with the visual editor:

```csharp
// create a new Spline with an asset stored in the StreamingAssets folder
var spline = new Spline( "demoRoute" );
spline.closePath();

// setup the tween just like we would any other tween and set it running
var splineTween = new SplineTween( transform, spline, 5f, true );
splineTween.setDelay( 0.5f )
	.setEaseType( EaseType.CubicInOut )
	.start();
```


#### Visual Path Editor

Speaking of the visual path editor, you can access it by creating an empty GameObject and adding the DummyPath script to it. The script is named in such a way that it will remind you do delete it when done editing your paths (hopefully). It is not required at runtime at all. The script is only needed when editing paths in the editor. The visual path editor lets you create, load and save paths right in the Unity editor.

ZestKit has a few different types of splines available that are automatically selected for you. If you have 2 points in your path obviously only a straight line is possible. If you have 3 points a quadratic bezier is used. If you have 4 points a cubic bezier is used and if you have more than 4 points a Catmull-Rom spline is used. The visual editor will automatically adjust itself depending on which spline type is used. If you want to use a straight line path even though you have more than 4 nodes you can do so by using the alternate constructor for the Spline class passing true as the second parameter.