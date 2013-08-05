This widget was originally released a com.qozix.MapView (https://github.com/moagrius/MapView).  It became obvious that a number of API-breaking changes were required (as well as a name-change, since MapView is a built-in widget in the Android framework), and this release is the result.

There have been several changes, the most important is that TileView supports addView, which is overriden to add child Views to the intermediary ViewGroup that manages it's visible children.  This means that you can add your own overlays, or path drawing implementations, or control layer, etc, without having to hack the core.

Other methods were moved around or updated, others removed or replaced entirely.

1.  In general, features that were non-performant or inconsistent have been removed or optimized.  Path drawing, for example, is more performant now.  Touch interception has been removed and replaced with event delegation.
1.  Features that were difficult but often requested have been added.  Tile transitions (fade-in) are now supported by default.
1.  The "Zoom" API has been removed.  There are no longer predefined Zoom levels - there are Detail Levels, but these are not represented by an integer or area.  Detail levels are registered with a float, rather than a size, and this float is tested during scale changes to find the most appropriate detail level.  Previously, each Zoom level was double the size of the last - now, there is no fixed math - you can have a detail level at 0.1, 0.25, 0.5, 0.75, 1.0, 3.0, and 10.0 (please don't really use 10.0 - just an example - a 10x scale will almost certainly create ANRs).
1.  Maximum scale is no longer 1.0.  However, it's still recommended that it be 1.0 - one of the primary drivers in a tile-based rendering engine is to show the least amount of distortion possible.  If you never use a max scale greater than 1.0, no tile set will ever show at greater than it's natural size.
1.  setShouldIntercept has been removed entirely.  This means that we only have to process the event once, which should help performance considerably.  You can listen for marker events with the new addMarkerEventListener which will not affect drag events.
1.  Asset decoding can be swapped out, using a BitmapDecoder implementation.
1.  Bitmap file name strings can be parsed with a custom implementation of a public interface.