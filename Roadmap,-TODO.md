- [ ] Support curved text
- [ ] Per-character text selection
- [ ] Clip canvas to fabric shape
- [ ] Color animation
- [ ] Stamp tool [like here](http://sketchpad.io/sketch/?src=mudcube/1)
- [ ] Paintbrush, streamer tools [like here](http://sketchpad.io/sketch/?src=mudcube/1)
- [ ] Global canvas zooming
- [ ] Correct path bounding box
- [ ] Add WebGL renderer
- [ ] Fix all bugs in the issue tracker :)

Completed:

- [x] Support SVG patterns
- [x] getBoundingRect
- [x] Support multitouch gestures
- [x] "text-align: justify" for text
- [x] Make origin of transformation dynamic (not always centered)
- [x] Animate multiple properties
- [x] Better SVG support (some of the current failures: [issue 165](https://github.com/kangax/fabric.js/issues/165))
- [x] Make Cufon-based text rendering optional (rely on native `strokeText`/`fillText` instead)
- [x] Option to enter mode when rotation and resizing don't happen at the same time
- [x] Support Node 0.6x
- [x] Separate object control from rendering (e.g. to render statically, without including "controls" module)
- [x] Support "static" fabric instance (without events; maybe move dynamic interactions into a module)
- [x] SVG export
- [x] Move `straighten`/`fxStraighten` out of `fabric.Object` into optional module (rarely used)
- [x] Support generic object groups (currently only one group — active selection — can exist on canvas)
- [x] object.on, object.off