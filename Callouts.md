Callouts are similar to [Markers](https://github.com/moagrius/TileView/wiki/Markers).  They are generally instantiated (and displayed) in reaction to a user event (e.g., a user taps a maker, then sees a Callout appear with further information about the point indicated by the marker).

Callouts exist on the z-layer above Markers, and are at the highest z-level of any of the prefabricated child Views of the TileView.

Callouts are destroyed whenever a touch event fires on the TileView.  Note that a Callout View might consume a touch event (e.g., a View.OnClickListener) and therefore not be dismissed.

Callouts do not have a mechanism equivalent to TileView.addMarkerEventListener, as touch events on the Callout should either be consumed, or destroy the Callout.

See also [Anchors](https://github.com/moagrius/TileView/wiki/Anchors)