Text rendering in fabric is done by adding `fabric.Text` objects to canvas. `fabric.Text` objects inherit from `fabric.Object` and so are just like any other objects — can be moved, rotated, scaled, etc.

One important distinction of `fabric.Text` objects is that they render text using certain font. That's why the font .js file — describing how glyphs are to be rendered — should be included in the page before text object is added/rendered on canvas.

Some of the free fonts are included as examples under /test/fonts — (http://github.com/kangax/fabric.js/tree/gh-pages/test/fonts); You can use Cufon builder to create them yourself (from .ttf, .otf, etc.) — http://cufon.shoqolate.com/generate/

Once font file is present, you can add text object to canvas like this:

<pre>
  canvas.add(new fabric.Text('foo', { 
    fontfamily: 'Delicious_500', 
    left: 100, 
    top: 100 
  }));
</pre>

Note how "fontfamily" option specifies which font to use to render this text object. In this case it's "Delicious_500" and it has to match what's defined in the font file:

<pre>
  Cufon.registerFont({ "w": 162, "face":{ "font-family": "Delicious_500", "font-weight": 500, ...
</pre>