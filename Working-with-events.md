Fabric exposes a number of events to allow for decoupled extensibility. To subscribe to these events, use `fabric.util.observeEvent` method. If you wish to fire an event, use `fabric.util.fireEvent`.

The list of currently-existing events is as follows:

* **Object related** — object:scaled, object:modified, object:moved, object:selected
* **Group related** — group:modified, group:selected, before:group:destroyed, after:group:destroyed
* **Selection related** — selection:cleared
* **Path related** — path:created
* **General** — after:render, mouse:up

**Example**

<pre>
// Outputting object's coordinates (in console's log) every time object is moved

fabric.util.observeEvent('object:moved', function(e) {
  var activeObject = e.memo.target;
  console.log(activeObject.get('left'), activeObject.get('top'));
});
</pre>