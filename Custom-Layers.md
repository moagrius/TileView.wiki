Most of the questions I get in issues involve adding some small piece of custom functionality that scales with the `TileView`.  The most direct way of doing this is usually to create a `ScalingLayout` and add it as a new layer to the `TileView`, then sync the scale of the `ScalingLayout` to the `TileView`.

There are any number of ways to do this, and the "best" is probably to subclass `ScalingLayout` and implement `TileViewEventListener`, but here's a very straightforward example with just a single custom class.

```
ackage com.qozix.tileviewtest;

import android.app.Activity;
import android.os.Bundle;

import com.qozix.layouts.ScalingLayout;
import com.qozix.tileview.TileView;

public class SecondActivity extends Activity {

    private ScalingLayout customLayer;

    @Override
    public void onCreate( Bundle savedInstanceState ) {
        // blah
        super.onCreate( savedInstanceState );
        // basic tileview
        TileView tileView = new TileView( this );
        tileView.setSize( 3090, 2536 );
        tileView.addDetailLevel( 1.0f, "tiles/boston/boston-500-%col%_%row%.jpg" );
        setContentView( tileView );        
        // custom layer
        customLayer = new ScalingLayout( this );
        tileView.addTileViewEventListener( listener );
        tileView.addView( customLayer );
    }
    private TileView.TileViewEventListenerImplementation listener = new TileView.TileViewEventListenerImplementation() {
        @Override
        public void onScaleChanged( double scale ) {
            customLayer.setScale( scale );
        }
    };
}
```

You can do pretty much whatever you want to the `ScalingLayout` instance - draw lines or shapes, add child Views, whatever.  Note that it will be the topmost layer by default, but you can use `addViewAt` to re-arrange order.

Source of `ScalingLayout`
https://github.com/moagrius/TileView/blob/master/src/com/qozix/layouts/ScalingLayout.java

Javadocs on `ScalingLayout`
http://moagrius.github.io/TileView/index.html?com/qozix/tileview/TileView.html

Search issues for "ScalingLayout" to see similar implementations
https://github.com/moagrius/TileView/search?q=ScalingLayout&type=Issues&utf8=%E2%9C%93