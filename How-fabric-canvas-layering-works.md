Markup like this:
```html
<div>
  <canvas id="c"></canvas>
</div>
```

Becomes (for interactive canvas) markup like this:
```html
<div>
  <div class="canvas-container">
    <canvas class="upper-canvas"></canvas>
    <canvas class="lower-canvas" id="c"></canvas>
  </div>
</div>
```

The order of various physical and functional "layers" of canvas:

    [    canvas overlay image      ]
                  ^
    [   canvas object selection    ]
                  ^
    [        canvas objects        ]
                  ^
    [       canvas background      ]
                  ^
    [         div container        ]

