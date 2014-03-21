By default, TileView is configured to load tiles (and samples) from assets.  This behavior is easily customizable.

The decode is preformed by a class that implements [BitmapDecoder](https://github.com/moagrius/TileView/blob/master/src/com/qozix/tileview/graphics/BitmapDecoder.java).  This interface requires a single method is defined - `public Bitmap decode( String fileName, Context context )`, which (obviously) accepts a String file name and a Context object and returns a Bitmap instance.

The default implementation is [BitmapDecoderAssets](https://github.com/moagrius/TileView/blob/master/src/com/qozix/tileview/graphics/BitmapDecoderAssets.java), which looks in the assets directory for the appropriately named image files and decodes them with AssetManager and BitmapFactory.

You're free to create you own implementation.  Just create the class and define your version of `decode`, and - as long as it return a valid Bitmap - the process can happen in any way you'd like.  You can grab tiles from a remote web server (e.g., [BitmapDecoderHttp](https://github.com/moagrius/TileView/blob/master/src/com/qozix/tileview/graphics/BitmapDecoderHttp.java)), or from the SD card; dynamically draw; parse SVG files; whatever - just return a Bitmap from the implementations `decode` method.

Use `TileView.setDecoder`, `TileView.setBitmapDecoder`, and/or `TileView.setDownsampleDecoder` to have the TileView instance use your custom implementation.