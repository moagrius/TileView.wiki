A Hot Spot is an area defined on the TileView that reacts when tapped.  The HotSpot class extends <a href="http://developer.android.com/reference/android/graphics/Region.html">android.graphics.Region</a>, and just adds an arbitrary tag (Object), and a member listener.  Regions can be simple (a single Rect) or complex (multiple Rects, or derived from a Path), so HotSpots can be any shape.

The Region defined by the HotSpot is virtually scaled with the TileView.

There are several signatures for adding HotSpots.  The allows the user to create his own HotSpot instances and add them directly - this is most useful for when complex drawing is required to outline the HotSpot.

A shortcut is to use one of the signatures that accepts a List of double[] arrays - each double is one "point" in the path.  The path start at the first point, and closes itself.  One signature accepts a listener as a second parameter; both return the HotSpot generated so additional operation (e.g., adding a listener) can be performed.

The HotSpotEventListener interface is used in 2 ways: first, a HotSpotEventListener can be attached to an instance of a HotSpot class.  Whenever a Tap event occurs that intersects the Region of the HotSpot, that listener is triggered (similar to View.OnClickListener).  Additionally, HotSpotEventListeners can be registered with the TileView instance directly.  Any listeners registered in this manner will trigger any time a Tap event occurs that intersects any HotSpot - the intesected HotSpot is the first parameter passed to the event handler, which contains an arbitrary Tag objects, so serves as a kind of event delegate.

Documentation: http://moagrius.github.io/TileView/index.html?com/qozix/tileview/hotspots/HotSpot.html