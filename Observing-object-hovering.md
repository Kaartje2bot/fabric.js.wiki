    // piggyback on `canvas.findTarget`, to fire "object:over" and "object:out" events

    canvas.findTarget = (function(originalFn) {
      return function() {
        var target = originalFn.apply(this, arguments);
        if (target) {
          fabric.util.fireEvent('object:over', { target: target });
          this._hoveredTarget = target;
        }
        else if (this._hoveredTarget) {
          fabric.util.fireEvent('object:out', { target: this._hoveredTarget });
          this._hoveredTarget = null;
        }
        return target;
      };
    })(canvas.findTarget);

    // now we can observe "object:over" and "object:out" events
    // in this example, object is set to red color on hover over and green color on hover out

    fabric.util.observeEvent('object:over', function(e) {
      console.log('over');
      e.memo.target.setFill('red');
      canvas.renderAll();
    });

    fabric.util.observeEvent('object:out', function(e) {
      console.log('out');
      e.memo.target.setFill('green');
      canvas.renderAll();
    });