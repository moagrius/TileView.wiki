A "marker" is not a specific class or instance - it's purely semantic and represents any View added through any of the `addMarker` signatures.

Marker views have their positions (x, y) updated according to the scale of the TileView, but the dimensions (width, height) are not scaled.

Marker views can also have anchor offsets - these are floats (one for each axis, x and y).  When laying out marker Views, the layout manager applies the anchor offsets, multiplied by the appropriate dimension, to the final position.  A marker with an anchor-x of -0.5 would be positioned horizontally centered over the pixel that corresponded to it's scaled x position.  This allows nubs and pointers to be used and indicate a specific point on the TileView.  It also allows marker views to be rendered entirely inside the bounds of the TileView (e.g., markers that would exist outside the topmost edge of the TileView's clip could be anchored to appear below the position point).

Like any View, markers can have event listeners attached (e.g., View.OnClickListener).  However, these listeners will consume the event, which will interrupt touch events (e.g., a drag operation).  While this is often desired, occasionally implementations (esp. those with very large marker Views) will find this creates a negative UX.  Users can use TileView.addMarkerEventListener to register marker tap events with the TileView itself as a delegate.  This registry is hit-tested on a Tap event of the TileView, and will not affect other touch events.

e.g.,

<pre>ImageView markerA = new ImageView(context);
markerA.setImageResource(R.drawable.some_image);
markerA.setTag("A");

ImageView markerB = new ImageView(context);
markerB.setImageResource(R.drawable.some_image);
markerB.setTag("B");

tileView.addMarker(markerA, 100, 100);
tileView.addMarker(markerB, 100, 200);

tileView.addMarkerEventListener(new MarkerEventListener(){
  @Override
  public void onMarkerTap( View view, int x, int y ){
    Log.d("Marker Event", "marker tag = " + view.getTag() );
  }
});</pre>

See also [Anchors](https://github.com/moagrius/TileView/wiki/Anchors)