- [ ] Support multitouch gestures (scale/rotate with 2 fingers; moving multiple object simultaneously; perhaps using [hammer.js](https://github.com/eightmedia/hammer.js))
- [ ] Support curved text
- [ ] Per-character text selection
- [ ] Support SVG patterns
- [ ] Clip canvas to fabric shape
- [ ] Color animation
- [ ] Stamp tool [like here](http://sketchpad.io/sketch/?src=mudcube/1)
- [ ] Paintbrush, streamer tools [like here](http://sketchpad.io/sketch/?src=mudcube/1)
- [ ] Fix all bugs in the issue tracker :)
- [ ] Global canvas zooming

Completed:

- [x] <del>"text-align: justify" for text</del>
- <del>Make origin of transformation dynamic (not always centered)</del>
- <del>Animate multiple properties</del>
- <del>Better SVG support (some of the current failures: [issue 165](https://github.com/kangax/fabric.js/issues/165))</del>
- <del>Make Cufon-based text rendering optional (rely on native `strokeText`/`fillText` instead)</del>
- <del>Option to enter mode when rotation and resizing don't happen at the same time</del>
- <del>Support Node 0.6x</del>
- <del>Separate object control from rendering (e.g. to render statically, without including "controls" module)</del>
- <del>Support "static" fabric instance (without events; maybe move dynamic interactions into a module)</del>
- <del>SVG export</del>
- <del>Move `straighten`/`fxStraighten` out of `fabric.Object` into optional module (rarely used)</del>
- <del>Support generic object groups (currently only one group — active selection — can exist on canvas)</del>
- <del>object.on, object.off</del>