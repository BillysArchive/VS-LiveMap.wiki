[Path](https://leafletjs.com/reference.html#path) is an abstract class that contains options and constants shared
between vector overlays.

Used in [[Circle Marker]], [[Ellipse Marker]], [[Polygon Marker]], [[Polyline Marker]], and [[Rectangle Marker]]

### Object

| key                 | type    | default     | description                                                                                                                                          |
|---------------------|---------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| stroke              | boolean | `true`      | Whether to draw stroke along the path. Set it to false to disable borders on polygons or circles                                                     |
| color               | string  | `'#3388FF'` | Stroke color                                                                                                                                         |
| weight              | number  | `3`         | Stroke width in pixels                                                                                                                               |
| opacity             | number  | `1.0`       | Stroke opacity                                                                                                                                       |
| lineCap             | string  | `'round'`   | A string that defines [shape to be used at the end](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linecap) of the stroke               |
| lineJoin            | string  | `'round'`   | A string that defines [shape to be used at the corners](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linejoin) of the stroke          |
| dashArray           | string  | `null`      | A string that defines the stroke [dash pattern](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dasharray)                               |
| dashOffset          | string  | `null`      | A string that defines the [distance into the dash pattern to start the dash](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dashoffset) |
| fill                | boolean | `depends`   | Whether to fill the path with color. Set it to false to disable filling on polygons or circles                                                       |
| fillColor           | string  | `*`         | Fill color. Defaults to the value of the `color` option                                                                                              |
| fillOpacity         | number  | `0.2`       | Fill opacity                                                                                                                                         |
| fillRule            | string  | `'evenodd'` | A string that defines [how the inside of a shape](https://developer.mozilla.org/docs/Web/SVG/Attribute/fill-rule) is determined                      |
| bubblingMouseEvents | boolean | `true`      | When true, a mouse event on this path will trigger the same event on the map                                                                         |
