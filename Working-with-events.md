Fabric exposes a number of events to allow for extensibility and decoupled functionality. To subscribe to events of particular canvas instance, use its `observe` method. If you wish to fire an event on a canvas, use its `fire` method. 

Note that events are always scoped per canvas instance, so they don't conflict with those of others. Clicking on canvas fires "mouse:down" and "mouse:up" on that exact canvas instance; clicking on another canvas fires events on that canvas instance.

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