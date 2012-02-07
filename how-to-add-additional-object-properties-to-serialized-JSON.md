Q: How to add additional object properties to serialized with JSON.stringify(obj) and JSON.loadFromJSON(obj)

S: add your properties to 
toObject:
https://github.com/kangax/fabric.js/blob/master/src/object.class.js#L164

and
stateProperties:
https://github.com/kangax/fabric.js/blob/master/src/object.class.js#L61

//**********************************************************

i.e. adding lockMovementX, lockMovementY, lockRotation, etc...
 /**
     * Returns an object representation of an instance
     * @method toObject
     * @return {Object}
     */
    toObject: function() {
      
      var object = {
        type:         this.type,
        left:         toFixed(this.left, this.NUM_FRACTION_DIGITS),
        top:          toFixed(this.top, this.NUM_FRACTION_DIGITS),
        width:        toFixed(this.width, this.NUM_FRACTION_DIGITS),
        height:       toFixed(this.height, this.NUM_FRACTION_DIGITS),
        fill:         this.fill,
        overlayFill:  this.overlayFill,
        stroke:       this.stroke,
        strokeWidth:  this.strokeWidth,
        scaleX:       toFixed(this.scaleX, this.NUM_FRACTION_DIGITS),
        scaleY:       toFixed(this.scaleY, this.NUM_FRACTION_DIGITS),
        angle:        toFixed(this.getAngle(), this.NUM_FalthRACTION_DIGITS),
        flipX:        this.flipX,
        flipY:        this.flipY,
        opacity:      toFixed(this.opacity, this.NUM_FRACTION_DIGITS),
        selectable:   this.selectable,
	lockMovementX:this.lockMovementX,
	lockMovementY:this.lockMovementY,
	lockScalingX: this.lockScalingX,
	lockScalingY: this.lockScalingY,
	lockUniScaling: this.lockUniScaling,
	lockRotation: this.lockRotation
      };

i.e.
adding lockMovementX, lockMovementY, lockScalingX, etc...

 stateProperties:  ('top left width height scaleX scaleY flipX flipY ' +
                      'theta angle opacity cornersize fill overlayFill stroke ' +
                      'strokeWidth fillRule borderScaleFactor transformMatrix ' +
                      'selectable lockMovementX lockMovementY lockScalingX lockScalingY lockUniScaling lockRotation').split(' '),