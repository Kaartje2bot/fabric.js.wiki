### 1.5.1

- Fix rendering of activeGroup objects while preserveObjectStacking is active. [ regression from #2083 ]
- Fix `fabric.Path` initialize with user options [#2117](https://github.com/kangax/fabric.js/pull/2117)
- Fix sorting of objects in activeGroup during rendering [#2130]. 
- Make sure that 'object.canvas' property is always set if the object is directly or indirectly on canvas [#2141]
- Fix _getTopLeftCoords function that was returning TopCenter [#2127]
- Fix events not being fired after resize with pinch zoom [#510]
- Fix mouse:over, mouse:out events not receiving event object [#2146]
- Don't include elements from `<metadata>` during SVG parsing [#2160]
- Fix some iText new glitches and old bugs about style deleting and inserting, faster function for get2dCursorLocation [#2153]
- Change bounding box calculation, made strokewidth always considered in dimensions. Switched group stroke default to 0 strokewidth. [#2155]
- Fix scaling function for object with strokewidth [#2178]
- Fix image fromObject restoring resizeFilter [#2164]
- Fix double application of filter upon image init [#2164]
- Fix image.filter.Resize toObject and fromObject [#2164]
- Fix strokeWidth calculation during resize operations [#2178]
- Fix iText selection on upperCanvas to support transformMatrix [#2173]
- Removed unnecessary calls to removeShadow and restoreGlobalCompositeOperation  [#2175]
- Fix the offset for pattern and gradients filling and stroking in text [#2183]
- Fix loading of stroke gradients from Object [#2182]
- Fix segmentation fault on node.js when image doesn't exist [#2193]
- Fix iText border selection when changing fontWeight [#2201]
- Fix calculation of object dimensions for geometry functions translation and scaling. [#2206]
- Fix iText cursor position on click at end of line [#2217]
- Fix error on parsing style string with trailing spaces [#2256]
- Fix delegated properties leaking on objects in a group when restoring from json [#2101]
- Fix cursor click position in rotated i-Text when origins different from TOPLEFT. [#2269]
### 1.5