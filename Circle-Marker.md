<img src="https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/4a9f276a-d6ef-41e7-b6a0-0aff080337b1" width="300" align="right" alt="Example json is at the bottom of the page" title="Example json is at the bottom of the page">

The circle marker is used to draw circle overlays on the map.

You can make distorted circles with the [[Ellipse Marker]].

<br clear="right"/>

## Circle

| key         | type                                                | default    | description                                                                 |
|-------------|-----------------------------------------------------|------------|-----------------------------------------------------------------------------|
| `"type"`    | string                                              | `"circle"` | **(required)** Type identifier for marker                                   |
| `"id"`      | string                                              | `null`     | **(required)** Unique id for the circle                                     |
| `"point"`   | [[Point]]                                           | `null`     | **(required)** Absolute world coordinate for circle (not relative to spawn) |
| `"options"` | [Circle&nbsp;Options](Circle-Marker#circle-options) | `null`     | Optional settings for the circle                                            |
| `"tooltip"` | [Tooltip&nbsp;Options](Tooltip-Options)             | `null`     | Optional tooltip settings for the circle                                    |
| `"popup"`   | [Popup&nbsp;Options](Popup-Options)                 | `null`     | Optional popup settings for the circle                                      |

## Circle Options

| key                     | type    | default         | description                                                                                                                                                                                      |
|-------------------------|---------|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"radius"`              | number  | `10`            | Radius of the circle, in blocks                                                                                                                                                                  |
| `"stroke"`              | boolean | `true`          | Whether to draw stroke along the path. Set it to false to disable borders on polygons or circles                                                                                                 |
| `"color"`               | string  | `"#3388FF"`     | Stroke color                                                                                                                                                                                     |
| `"weight"`              | number  | `3`             | Stroke width in pixels                                                                                                                                                                           |
| `"opacity"`             | number  | `1.0`           | Stroke opacity                                                                                                                                                                                   |
| `"lineCap"`             | string  | `"round"`       | A string that defines [shape to be used at the end](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linecap) of the stroke                                                           |
| `"lineJoin"`            | string  | `"round"`       | A string that defines [shape to be used at the corners](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linejoin) of the stroke                                                      |
| `"dashArray"`           | string  | `null`          | A string that defines the stroke [dash pattern](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dasharray)                                                                           |
| `"dashOffset"`          | string  | `null`          | A string that defines the [distance into the dash pattern to start the dash](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dashoffset)                                             |
| `"fill"`                | boolean | `depends`       | Whether to fill the path with color. Set it to false to disable filling on polygons or circles                                                                                                   |
| `"fillColor"`           | string  | `*`             | Fill color. Defaults to the value of the `color` option                                                                                                                                          |
| `"fillOpacity"`         | number  | `0.2`           | Fill opacity                                                                                                                                                                                     |
| `"fillRule"`            | string  | `"evenodd"`     | A string that defines [how the inside of a shape](https://developer.mozilla.org/docs/Web/SVG/Attribute/fill-rule) is determined                                                                  |
| `"bubblingMouseEvents"` | boolean | `true`          | When true, a mouse event on this circle will trigger the same event on the map                                                                                                                   |
| `"interactive"`         | boolean | `true`          | If false, the circle will not emit mouse events and will act as a part of the underlying map                                                                                                     |
| `"pane"`                | string  | `"overlayPane"` | By default the circle will be added to the map's [overlay pane](https://leafletjs.com/reference.html#map-overlaypane). Overriding this option will cause the circle to be placed on another pane |
| `"attribution"`         | string  | `null`          | String to be shown in the attribution control                                                                                                                                                    |

## Circle Example

A screenshot of this example is shown at the top of this page.

```json
{
  "id": "example_circle_marker",
  "label": "Example Circle",
  "markers": [
    {
      "type": "circle",
      "id": "unique_id_001",
      "point": [512000, 512000],
      "options": {
        "radius": 20,
        "color": "#00FF00"
      },
      "tooltip": {
        "content": "This is a green circle",
        "direction": "top",
        "offset": [0, -20]
      }
    }
  ]
}
```
