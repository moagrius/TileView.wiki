1.  Simplify.
1.  De-couple.  TileView itself should be a single View; ZoomPanLayout should be super for several subclasses, including MutliAxisScrollView and TileViewStack.
1.  Tile instances should manage their own threading and state.
1.  Plugin architecture.  Opt-in for markers, paths, hotspots, etc.
1.  Allow reuse of Bitmap instances.
1.  Allow null Bitmaps (or bitmaps not found); accommodate previous tile sets (consider null as fully opaque, or fully transparent).