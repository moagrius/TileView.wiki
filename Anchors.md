Both Markers and Callouts can be laid out using "anchors".  An anchor is a float value.  When the manager does its layout pass, the math is as follows:

```
child.x = layoutParams.x + (child.width * anchorX);
child.y = layoutParams.y + (child.height * anchorY);
```

So, for example, anchors of -0.5f, -1.0f would position the View directly above (-100% height) the pixel specified by it's layout instructions, and centered horizontally (-50% width).

Anchors can generally be set globally e.g., `TileView.setMarkerAnchorPoints`, or as parameters in an addMarker or addCallout method e.g., `TileView.addMarker( View view, int x, int y, float anchorX, float anchorY );`