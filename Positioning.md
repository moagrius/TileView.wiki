In general, positioning methods accept 2 doubles, x and y.

These are doubles, rather than ints, to support relative positioning.  With TileView.defineRelativeBounds, a user can use any type of coordinate system (e.g., latitude and longitude), and position methods will use those bounds to determine the actual pixel point.

If TileView.defineRelativeBounds has not been called, the size (via TileView.setSize) of the TileView is used as the base of relative positions.

In some cases, a method might accept an array of doubles (or, more commonly, a List of double arrays).  This array should always contain 2 members - the member at index 0 is the x value; the member at index 1 is the y value.