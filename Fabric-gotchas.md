- left/top values of all objects (including groups) correspond to an object's center, and are relative to top/left corner of a canvas. left/top values of objects in groups are relative to groups' centers.

- SVG parsing doesn't work with node 0.6.8. [This is due to one of fabric dependencies — o3-xml](https://github.com/ajaxorg/node-o3-xml/issues/23#issuecomment-3705238).