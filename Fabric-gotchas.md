- Left/Top values of all objects (including groups) correspond to an object's center, and are relative to top/left corner of a canvas. Left/Top values of objects in groups are relative to groups' centers.

- `new fabric.Canvas('foo')` wraps `<canvas id="foo">` element with a `<div>` one, and adds another (absolutely positioned) canvas element on top of existing canvas (the one with id="foo"). This only happens for dynamic canvases (`fabric.Canvas`), not static ones (`fabric.StaticCanvas`). Also see [[How fabric canvas layering works]].

- when object coordinates/boundaries don't match to those detected by selection, you might need to call `canvas.calcOffset()`. This recalculates canvas' (cached) coordinates, that are used for such detection.