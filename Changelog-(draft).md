### 1.6.0

- Fix rendering of activeGroup objects while preserveObjectStacking is active. [ regression from #2083 ]
- Fix `fabric.Path` initialize with user options [#2117](https://github.com/kangax/fabric.js/pull/2117)
- Fix sorting of objects in activeGroup during rendering [#2130](https://github.com/kangax/fabric.js/pull/2130). 
- Make sure that 'object.canvas' property is always set if the object is directly or indirectly on canvas [#2141](https://github.com/kangax/fabric.js/pull/2141)
- Fix _getTopLeftCoords function that was returning TopCenter [#2127](https://github.com/kangax/fabric.js/pull/2127)
- Fix events not being fired after resize with pinch zoom [#510](https://github.com/kangax/fabric.js/pull/510)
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
- Fix mouse position when the canvas is in a complex style scrolling situation [#2128]
- Fix parser regex for not parsing svg tags attribute [#2311]
- Add id attribute to standard attribute parsing from SVG elements [#2317]
- Fix text decoration opacity [#2310]
- Add simple color animation utility in /src/util/animate_color.js [#2328]
- Fix itext paste function to check for source of copied text and strip carriage returns (\r)[#2336]
- Fix pattern class serialize the source using toDataURL if available [#2335]
- Fix imageSmoothingEnabled warning on chrome and reinit the property after setDimensions [#2337]
- Add ability to parse path elements with no path specified. [#2344]
- Fix shiftClick with activeGroup in case of normal and scaled groups [#2342]
- Add support for colors in shadow svg export [#2349]
- Add support for inner viewBoxes in svg parsing [#2345]
- Fix BoundingBox calculation for pathGroups that have inner transformMatrix [#2348]
- Fix export toObject to include transformMatrix property [#2350]
- Fix textbox class to supporto toSVG() and newest style fixes [#2347]
(https://github.com/kangax/fabric.js/pull/2347)
- Fix regression on text ( textDecoration and textlinebackground ) [#2354](https://github.com/kangax/fabric.js/pull/2354)
- Add support for multi keys chars using onInput event [#2352](https://github.com/kangax/fabric.js/pull/2352)
- Fix iText and textbox entering in edit mode if clicked on a corner [#2393](https://github.com/kangax/fabric.js/pull/2393)
- Fix iText styles error when in justify align [#2370](https://github.com/kangax/fabric.js/pull/2370)
- Add support for shadow export in svg for groups, pathgroups and images. [#2364]
- Add rendering shadows for groups [#2364](https://github.com/kangax/fabric.js/pull/2364)
- Add support for parsing nested SVGs  x and y attributes [#2399](https://github.com/kangax/fabric.js/pull/2399)
- Add support for gradientTransform in setGradient(fill or stroke) [#2401](https://github.com/kangax/fabric.js/pull/2401)
- Fix Error in svg parsed that was stopping on gradient color-stop missing stop attribute [#2414](https://github.com/kangax/fabric.js/pull/2414)


### 1.5.0