To remove a group parse through each obj in the group and manually remove it from the Canvas.

```js
if (canvas.getActiveGroup()) {
  canvas.getActiveGroup().forEachObject(function(a) {
    canvas.remove(a);
  }, this);
}
```