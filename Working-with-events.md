Fabric exposes a number of events to allow for extensibility and decoupled functionality. To subscribe to events of particular canvas instance, use its `observe` method. If you wish to fire an event on a canvas, use its `fire` method. 

Note that events are always scoped per canvas instance, so they don't conflict with those of others. Clicking on canvas fires "mouse:down" and "mouse:up" on that exact canvas instance; clicking on another canvas fires events on that canvas instance.

The list of currently-existing events is as follows:

**Object related**

- object:moved — fired continuously during object movement
- object:scaled — fired after object is scaled
- object:modified — fired after object is modified (moved, scaled, rotated)
- object:selected — fired when object is selected

**Group related**

- group:modified — fired after group is modified (moved, scaled, rotated)
- group:selected — fired after group is selected
- before:group:destroyed — fired before group is destroyed
- after:group:destroyed — fired after group is destroyed

**Selection related**

- selection:cleared — fired after selection is cleared

**Path related**

- path:created — fired when (free-drawn) path is created

**General**

- after:render — fired continuously after each frame is rendered
- mouse:up — fired when mouseup event occurred on canvas
- mouse:down — fired when mousedown event occurred on canvas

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