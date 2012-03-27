See [event inspector demo](http://fabricjs.com/events/).

Fabric exposes a number of events to allow for extensibility and decoupled functionality. To subscribe to events of particular canvas instance, use its `observe` method. If you wish to fire an event on a canvas, use its `fire` method. 

Note that events are always scoped per canvas instance, so they don't conflict with those of others. Clicking on canvas fires "mouse:down" and "mouse:up" on that exact canvas instance; clicking on another canvas fires events on that canvas instance.

The list of currently-existing events is as follows:

**Object related**

- object:moving — fired continuously during object movement
- object:scaling - fired continuously during object scaling
- object:rotating - fired continuously during object rotating
- object:modified — fired after object is modified (moved, scaled, rotated)
- object:selected — fired when object is selected
- object:over — fired when mouse is over object
- object:out — fired when mouse is moved away from object

**Selection related**

- selection:created — fired after selection is created (after active group is created)
- before:selection:cleared — fired before selection is cleared (before active group is destroyed)
- selection:cleared — fired after selection is cleared (after active group is destroyed)

**Path related**

- path:created — fired when (free-drawn) path is created

**General**

- after:render — fired continuously after each frame is rendered

**Mouse**

- mouse:up — fired when mouseup event occurred on canvas
- mouse:down — fired when mousedown event occurred on canvas

**Example**

```javascript
// Outputting object's coordinates (in console's log) every time object is moved

var canvas = new fabric.Element('my-canvas');
...
canvas.observe('object:moved', function(e) {
  var activeObject = e.memo.target;
  console.log(activeObject.get('left'), activeObject.get('top'));
});
```

```javascript
// piggyback on `canvas.findTarget`, to fire "object:over" and "object:out" events
canvas.findTarget = (function(originalFn) {
  return function() {
    var target = originalFn.apply(this, arguments);
    if (target) {
      if (this._hoveredTarget !== target) {
        canvas.fire('object:over', { target: target });
        if (this._hoveredTarget) {
          canvas.fire('object:out', { target: this._hoveredTarget });
        }
        this._hoveredTarget = target;
      }
    }
    else if (this._hoveredTarget) {
      canvas.fire('object:out', { target: this._hoveredTarget });
      this._hoveredTarget = null;
    }
    return target;
  };
})(canvas.findTarget);
```

```javascript
//piggyback on mouseup for object mouseup
main.canvas._onMouseUp = (function(originalFn) {
	return function(e) {
		_this = main.canvas;
		_this.__onMouseUp(e);
		if (_this.getActiveObject()) {
			_this.fire('object:mouseup', { target: _this.getActiveObject() }, e);	
		}
        	removeListener(fabric.document, 'mouseup', _this._onMouseUp);
        	fabric.isTouchSupported && removeListener(fabric.document, 'touchend', _this._onMouseUp);
       		removeListener(fabric.document, 'mousemove', _this._onMouseMove);
        	fabric.isTouchSupported && removeListener(fabric.document, 'touchmove', _this._onMouseMove);
        	addListener(_this.upperCanvasEl, 'mousemove', _this._onMouseMove);
       		fabric.isTouchSupported && addListener(_this.upperCanvasEl, 'touchmove', _this._onMouseMove);
	};
})(main.canvas.setActiveObject);
```