<img src="https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/3b7dc5ef-a927-467f-b90b-538a241f2146" width="300" align="right" alt="Example json is at the bottom of the page" title="Example json is at the bottom of the page">

The ellipse marker is used to draw ellipse overlays on the map.

You can make perfect circles with the [[Circle Marker]].

<br clear="right"/>

## Ellipse

| key         | type                                                   | default     | description                                                                                |
|-------------|--------------------------------------------------------|-------------|--------------------------------------------------------------------------------------------|
| `"type"`    | string                                                 | `"ellipse"` | **(required)** Type identifier for marker                                                  |
| `"id"`      | string                                                 | `null`      | **(required)** Unique id for the ellipse                                                   |
| `"point"`   | [[Point]]                                              | `null`      | **(required)** Absolute (not relative to spawn) world coordinates for the ellipse's center |
| `"options"` | [Ellipse&nbsp;Options](Ellipse-Marker#ellipse-options) | `null`      | Optional settings for the ellipse                                                          |
| `"tooltip"` | [Tooltip&nbsp;Options](Tooltip-Options)                | `null`      | Optional tooltip settings for the ellipse                                                  |
| `"popup"`   | [Popup&nbsp;Options](Popup-Options)                    | `null`      | Optional popup settings for the ellipse                                                    |

## Ellipse Options

| key                     | type      | default         | description                                                                                                                                                                                        |
|-------------------------|-----------|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"radii"`               | [[Point]] | `[10, 10]`      | The semi-major and semi-minor axis in blocks                                                                                                                                                       |
| `"tilt"`                | number    | `0`             | Rotation angle, in degrees, clockwise                                                                                                                                                              |
| `"stroke"`              | boolean   | `true`          | Whether to draw stroke along the path. Set it to false to disable borders on polygons or circles                                                                                                   |
| `"color"`               | string    | `"#3388FF"`     | Stroke color                                                                                                                                                                                       |
| `"weight"`              | number    | `3`             | Stroke width in pixels                                                                                                                                                                             |
| `"opacity"`             | number    | `1.0`           | Stroke opacity                                                                                                                                                                                     |
| `"lineCap"`             | string    | `"round"`       | A string that defines [shape to be used at the end](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linecap) of the stroke                                                             |
| `"lineJoin"`            | string    | `"round"`       | A string that defines [shape to be used at the corners](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linejoin) of the stroke                                                        |
| `"dashArray"`           | string    | `null`          | A string that defines the stroke [dash pattern](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dasharray)                                                                             |
| `"dashOffset"`          | string    | `null`          | A string that defines the [distance into the dash pattern to start the dash](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dashoffset)                                               |
| `"fill"`                | boolean   | `depends`       | Whether to fill the path with color. Set it to false to disable filling on polygons or circles                                                                                                     |
| `"fillColor"`           | string    | `*`             | Fill color. Defaults to the value of the `color` option                                                                                                                                            |
| `"fillOpacity"`         | number    | `0.2`           | Fill opacity                                                                                                                                                                                       |
| `"fillRule"`            | string    | `"evenodd"`     | A string that defines [how the inside of a shape](https://developer.mozilla.org/docs/Web/SVG/Attribute/fill-rule) is determined                                                                    |
| `"bubblingMouseEvents"` | boolean   | `true`          | When true, a mouse event on this ellipse will trigger the same event on the map                                                                                                                    |
| `"interactive"`         | boolean   | `true`          | If false, the ellipse will not emit mouse events and will act as a part of the underlying map                                                                                                      |
| `"pane"`                | string    | `"overlayPane"` | By default the ellipse will be added to the map's [overlay pane](https://leafletjs.com/reference.html#map-overlaypane). Overriding this option will cause the ellipse to be placed on another pane |
| `"attribution"`         | string    | `null`          | String to be shown in the attribution control                                                                                                                                                      |

## Ellipse Example

A screenshot of this example is shown at the top of this page.

```json
{
  "id": "example_ellipse_marker",
  "label": "Example Ellipse",
  "markers": [
    {
      "type": "ellipse",
      "id": "unique_id_001",
      "point": [512000, 512000],
      "options": {
        "radii": [30, 100],
        "tilt": 30
      }
    }
  ]
}
```
