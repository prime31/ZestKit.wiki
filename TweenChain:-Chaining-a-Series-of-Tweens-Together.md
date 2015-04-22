The TweenChain class lets you run a series of tweens one after the other. In the example below the quad will have it's scale animated and when that completes the eulerAngles will be animated. Note that you can chain as many tweens together as you would like and they can act on completely different objects as well.


```csharp
var chain = new TweenChain();
chain.appendTween( quad.ZKlocalScaleTo( 0.5f, new Vector3( 2f, 2f, 2f ) ).setLoops( LoopType.PingPong ) )
	.appendTween( quad.ZKeulersTo( 1f, new Vector3( 0f, 0f, 180f ) ).setLoops( LoopType.PingPong ) )
	.setCompletionHandler( t => Debug.Log( "TweenChain done: " + t ) )
	.start();
```