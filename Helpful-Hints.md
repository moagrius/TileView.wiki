<dl>
  <dt>Getting positions visually</dt>
  <dd>Here's a litle photoshop script that'll create a text layer with the name of all other layers and the x and y position of that layer - this can be handy for grabbing long lists of positions when placing markers visually in PhotoShop.  Just copy to a .js or .jsx file, save it somewhere, then run it from PhotoShop with File &gt; Scripts &gt; Browse.  This should work as far back as CS0 up to the current version (CS6 at the time of this writing).
   <pre><code>function main() {
	app.preferences.rulerUnits = Units.PIXELS;
	var obj = app.activeDocument;
	var layers = obj.artLayers;
	var positions = [];
	for( var i = 0; i &lt; layers.length; i++) {
		var layer = layers[i];
		if(!layer.visible) continue;
		var x = layer.bounds[0];
		var y = layer.bounds[1];
		var n = layer.name;
		var str = n + ": " + x + ", " + y;
		positions.push(str);
	}
	var textfield = layers.add();
	textfield.kind = LayerKind.TEXT;
	textfield.textItem.contents = positions.join("\r");
	textfield.textItem.size = 12;
}
main();</code></pre>
</dl>