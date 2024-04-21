<img src="https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/8da06bab-3862-4224-b060-b263f5c43312" width="300" align="right" alt="Example json is at the bottom of the page" title="Example json is at the bottom of the page">

The rectangle marker is used to draw rectangle overlays on the map.

This is mostly used to show specific areas/sections of the world such as protected claims, cities, nations, etc.

You can make more detailed shapes with the [[Polygon Marker]].

<br clear="right"/>

## Rectangle

| key         | type                                                         | default       | description                                                                                            |
|-------------|--------------------------------------------------------------|---------------|--------------------------------------------------------------------------------------------------------|
| `"type"`    | string                                                       | `"rectangle"` | **(required)** Type identifier for marker                                                              |
| `"id"`      | string                                                       | `null`        | **(required)** Unique id for the rectangle                                                             |
| `"point"`   | [[Point](Point), [Point](Point)]                             | `null`        | **(required)** Absolute (not relative to spawn) world coordinates for the rectangle's opposing corners |
| `"options"` | [Rectangle&nbsp;Options](Rectangle-Marker#rectangle-options) | `null`        | Optional settings for the rectangle                                                                    |
| `"tooltip"` | [Tooltip&nbsp;Options](Tooltip-Options)                      | `null`        | Optional tooltip settings for the rectangle                                                            |
| `"popup"`   | [Popup&nbsp;Options](Popup-Options)                          | `null`        | Optional popup settings for the rectangle                                                              |

## Rectangle Options

| key                     | type    | default         | description                                                                                                                                                                                            |
|-------------------------|---------|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"smoothFactor"`        | number  | `1.0`           | How much to simplify the rectangle on each zoom level. More means better performance and smoother look, and less means more accurate representation                                                    |
| `"noClip"`              | boolean | `false`         | Disable rectangle clipping                                                                                                                                                                             |
| `"stroke"`              | boolean | `true`          | Whether to draw stroke along the path. Set it to false to disable borders on polygons or circles                                                                                                       |
| `"color"`               | string  | `"#3388FF"`     | Stroke color                                                                                                                                                                                           |
| `"weight"`              | number  | `3`             | Stroke width in pixels                                                                                                                                                                                 |
| `"opacity"`             | number  | `1.0`           | Stroke opacity                                                                                                                                                                                         |
| `"lineCap"`             | string  | `"round"`       | A string that defines [shape to be used at the end](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linecap) of the stroke                                                                 |
| `"lineJoin"`            | string  | `"round"`       | A string that defines [shape to be used at the corners](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linejoin) of the stroke                                                            |
| `"dashArray"`           | string  | `null`          | A string that defines the stroke [dash pattern](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dasharray)                                                                                 |
| `"dashOffset"`          | string  | `null`          | A string that defines the [distance into the dash pattern to start the dash](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dashoffset)                                                   |
| `"fill"`                | boolean | `depends`       | Whether to fill the path with color. Set it to false to disable filling on polygons or circles                                                                                                         |
| `"fillColor"`           | string  | `*`             | Fill color. Defaults to the value of the `color` option                                                                                                                                                |
| `"fillOpacity"`         | number  | `0.2`           | Fill opacity                                                                                                                                                                                           |
| `"fillRule"`            | string  | `"evenodd"`     | A string that defines [how the inside of a shape](https://developer.mozilla.org/docs/Web/SVG/Attribute/fill-rule) is determined                                                                        |
| `"bubblingMouseEvents"` | boolean | `true`          | When true, a mouse event on this rectangle will trigger the same event on the map                                                                                                                      |
| `"interactive"`         | boolean | `true`          | If false, the rectangle will not emit mouse events and will act as a part of the underlying map                                                                                                        |
| `"pane"`                | string  | `"overlayPane"` | By default the rectangle will be added to the map's [overlay pane](https://leafletjs.com/reference.html#map-overlaypane). Overriding this option will cause the rectangle to be placed on another pane |
| `"attribution"`         | string  | `null`          | String to be shown in the attribution control                                                                                                                                                          |

## Rectangle Example

A screenshot of this example is shown at the top of this page.

```json
{
  "id": "example_rectangle_layer",
  "label": "Example Rectangle",
  "markers": [
    {
      "type": "rectangle",
      "id": "unique_id_001",
      "points": [[512000, 512000], [512150, 512100]]
    }
  ]
}
```
