ZestKit has built in tweens for all of the most commonly tweened properties. Sometimes you may want to tween a property that is custom to your class or that ZestKit doesn't have a built in tween for. For these cases the PropertyTweens class can do the task. With PropertyTweens you can tween any int, float, Vector2/3/4, Quaternion or Color/32 property anywhere. Let's take a look at 2 examples. The first one will tween the Unity LensFlare color property and the second will tween a custom class property.

```csharp
PropertyTweens.colorPropertyTo( lensFlare, "color", lensFlare.color, Color.blue, 0.5f )
	.start();
```


```csharp
public class MyClass
{
    public Vector2 myVector { get; set; }
}

PropertyTweens.vector2PropertyTo( myClassInstance, "myVector", myClassInstance.myVector, Vector2.one, 0.5f )
	.start();
```