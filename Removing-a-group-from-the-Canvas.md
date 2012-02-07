to remove a group parse through each obj in the group and manually remove it from the Canvas.

if (canvas.getActiveGroup()) {
			canvas.getActiveGroup().forEachObject(function(a) {
      			canvas.remove(a);
}, this);