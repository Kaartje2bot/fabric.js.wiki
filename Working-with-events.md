Fabric exposes a number of events to allow for extensibility and decoupled functionality. To subscribe to events of particular canvas instance, use its `observe` method. If you wish to fire an event on a canvas, use its `fire` method.

The list of currently-existing events is as follows:

* **Object related** — object:scaled, object:modified, object:moved, object:selected
* **Group related** — group:modified, group:selected, before:group:destroyed, after:group:destroyed
* **Selection related** — selection:cleared
* **Path related** — path:created
* **General** — after:render, mouse:up, mouse:down

**Example**

<pre>
// Outputting object's coordinates (in console's log) every time object is moved

var canvas = new fabric.Element('my-canvas');
...
canvas.observe('object:moved', function(e) {
  var activeObject = e.memo.target;
  console.log(activeObject.get('left'), activeObject.get('top'));
});
</pre>