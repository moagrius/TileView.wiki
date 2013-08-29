In general, positioning methods accept 2 doubles, x and y.

These are doubles, rather than ints, to support relative positioning.  With TileView.defineRelativeBounds, a user can use any type of coordinate system (e.g., latitude and longitude), and position methods will use those bounds to determine the actual pixel point.

If TileView.defineRelativeBounds has not been called, the size (via TileView.setSize) of the TileView is used as the base of relative positions.

In some cases, a method might accept an array of doubles (or, more commonly, a List of double arrays).  This array should always contain 2 members - the member at index 0 is the x value; the member at index 1 is the y value.

## Examples
### Pixel coordinates

The following example is using pixel coordinates:
<pre>
	TileView tileView;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);

		// Create our TileView
		tileView = new TileView(this);

		// Set the minimum parameters
		tileView.setSize(9040,7608);
		tileView.addDetailLevel(1f, "tiles/1000_%col%_%row%.jpg", "downsamples/map.jpg");
		
		// Add the view to display it
		setContentView(tileView);
		
		// Define the bounds using the map size in pixel
		tileView.defineRelativeBounds(0, 0, 9040, 7608);
		
		// Create the imageview that will be used to display the marker
		ImageView markerA = new ImageView(this);
		markerA.setImageResource(R.drawable.maps_marker_blue);
		markerA.setTag("Marker title");

		// Put the marker at the position 6765, 4238 on the map
		tileView.addMarker(markerA, 6765, 4238, -0.5f, -1.0f);
	}
</pre>

### Geo-location coordinates

The following example is using pixel coordinates. First you have to define the coordinate of the top left pixel of your map and the coordinate of the bottom right pixel of your map (you can use Google Map for example, with a right click, "More information on this point" you will have the coordinates of the point).

<pre>
	TileView tileView;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);

		// Create our TileView
		tileView = new TileView(this);

		// Set the minimum parameters
		tileView.setSize(9040,7608);
		tileView.addDetailLevel(1f, "tiles/1000_%col%_%row%.jpg", "downsamples/map.jpg");
		
		// Add the view to display it
		setContentView(tileView);
		
		// Define the bounds using the coordinates found using Google Map
		tileView.defineRelativeBounds(43.955545,4.797891, 43.941394, 4.820776);
		
		// Create the imageview that will be used to display the marker
		ImageView markerA = new ImageView(this);
		markerA.setImageResource(R.drawable.maps_marker_blue);
		markerA.setTag("Marker title");

		// Put the marker at the position 6765, 4238 on the map
		tileView.addMarker(markerA, 43.951208, 4.806939, -0.5f, -1.0f);
	}
</pre>