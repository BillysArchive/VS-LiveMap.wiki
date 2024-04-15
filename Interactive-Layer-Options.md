Some [Layers](https://leafletjs.com/reference.html#layer) can be
made [interactive](https://leafletjs.com/reference.html#interactive-layer) - when the user interacts with such a layer,
mouse events like click and mouseover can be handled.

### Object

| key                 | type    | default | description                                                                                 |
|---------------------|---------|---------|---------------------------------------------------------------------------------------------|
| bubblingMouseEvents | boolean | `true`  | When true, a mouse event on this layer will trigger the same event on the map               |
| interactive         | boolean | `true`  | If false, the layer will not emit mouse events and will act as a part of the underlying map |
