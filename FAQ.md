**How can I reference existing objects on canvas?**
<p style="margin-left:10px"><code>canvas.getObjects()<code> returns an array of all objects on canvas; `canvas.item(n)` returns n-th object on canvas (where indexing is associated with z-order)</p>

**How can I change object's properties?**<br><br>
Using `fabric.Object#set` method (e.g.: `rect.set('width', 100).set('height', 50)` or `rect.set({ width: 100, height: 50 })`)

**How can I change background color of canvas area?**<br><br>
Using "backgroundColor" property of `fabric.Element` instance. E.g.: `canvas.backgroundColor = 'red'` or `canvas.backgroundColor = rgba(0, 255, 0, 0.5)`