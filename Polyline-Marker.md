The polyline marker is used to draw polyline overlays on the map.

## Polyline

| key         | type                                                      | default      | description                                                                                                                                                                                                                                           |
|-------------|-----------------------------------------------------------|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"type"`    | string                                                    | `"polyline"` | **(required)** Type identifier for marker                                                                                                                                                                                                             |
| `"id"`      | string                                                    | `null`       | **(required)** Unique id for the polyline                                                                                                                                                                                                             |
| `"points"`  | [[Point]][] \|<br>[[Point]][][] \|<br>[[Point]][][][]     | `null`       | **(required)** Absolute world coordinates for polyline(s) (not relative to spawn). This can be a point array for a simple polyline, or an array of point arrays for multiple polylines, or even an array or arrays of point arrays for multiple lines |
| `"options"` | [Polyline&nbsp;Options](Polyline-Marker#polyline-options) | `null`       | Optional settings for the polyline                                                                                                                                                                                                                    |
| `"tooltip"` | [Tooltip&nbsp;Options](Tooltip-Options)                   | `null`       | Optional tooltip settings for the polyline                                                                                                                                                                                                            |
| `"popup"`   | [Popup&nbsp;Options](Popup-Options)                       | `null`       | Optional popup settings for the polyline                                                                                                                                                                                                              |

## Polyline Options

| key                     | type    | default         | description                                                                                                                                                                                          |
|-------------------------|---------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"smoothFactor"`        | number  | `1.0`           | How much to simplify the polyline on each zoom level. More means better performance and smoother look, and less means more accurate representation                                                   |
| `"noClip"`              | boolean | `false`         | Disable polyline clipping                                                                                                                                                                            |
| `"stroke"`              | boolean | `true`          | Whether to draw stroke along the path. Set it to false to disable borders on polylines or circles                                                                                                    |
| `"color"`               | string  | `"#3388FF"`     | Stroke color                                                                                                                                                                                         |
| `"weight"`              | number  | `3`             | Stroke width in pixels                                                                                                                                                                               |
| `"opacity"`             | number  | `1.0`           | Stroke opacity                                                                                                                                                                                       |
| `"lineCap"`             | string  | `"round"`       | A string that defines [shape to be used at the end](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linecap) of the stroke                                                               |
| `"lineJoin"`            | string  | `"round"`       | A string that defines [shape to be used at the corners](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-linejoin) of the stroke                                                          |
| `"dashArray"`           | string  | `null`          | A string that defines the stroke [dash pattern](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dasharray)                                                                               |
| `"dashOffset"`          | string  | `null`          | A string that defines the [distance into the dash pattern to start the dash](https://developer.mozilla.org/docs/Web/SVG/Attribute/stroke-dashoffset)                                                 |
| `"bubblingMouseEvents"` | boolean | `true`          | When true, a mouse event on this polyline will trigger the same event on the map                                                                                                                     |
| `"interactive"`         | boolean | `true`          | If false, the polyline will not emit mouse events and will act as a part of the underlying map                                                                                                       |
| `"pane"`                | string  | `"overlayPane"` | By default the polyline will be added to the map's [overlay pane](https://leafletjs.com/reference.html#map-overlaypane). Overriding this option will cause the polyline to be placed on another pane |
| `"attribution"`         | string  | `null`          | String to be shown in the attribution control                                                                                                                                                        |

## Polyline Example

Sample layer with four different kinds of polylines.

```json
{
    "id": "example_layer",
    "label": "Example Polylines",
    "markers": [
        {
            "type": "polyline",
            "id": "simple_polyline",
            "points": [[511900, 511900], [512000, 511900], [512025, 512000], [511900, 512100], [511850, 511975]],
            "options": {
                "color": "#ff0000"
            }
        },
        {
            "type": "polyline",
            "id": "multiple_polylines_001",
            "points": [
                [[512100, 512100], [512200, 512100], [512225, 512200], [512100, 512300], [512050, 512175]],
                [[512150, 512150], [512175, 512200], [512100, 512175]]
            ],
            "options": {
                "color": "#00ff00"
            }
        },
        {
            "type": "polyline",
            "id": "multiple_polylines_002",
            "points": [
                [[511900, 512150], [511915, 512200], [511975, 512200], [511925, 512225], [511950, 512260], [511900, 512230], [511850, 512260], [511875, 512225], [511825, 512200], [511885, 512200]],
                [[512100, 511900], [512150, 511950], [512075, 511975]]
            ],
            "options": {
                "color": "#0000ff"
            }
        },
        {
            "type": "polyline",
            "id": "multiple_polylines_003",
            "points": [
                [
                    [[511700, 512000], [511815, 512100], [511775, 511800], [511600, 512000]],
                    [[511700, 511900], [511770, 512030], [511770, 511850]]
                ],
                [
                    [[511900, 511700], [511950, 511750], [511875, 511775]]
                ]
            ],
            "options": {
                "color": "#ffff00"
            }
        }
    ]
}
```

## What it looks like

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/e3f77404-e0ac-4dfe-ac93-66d365d388b8)
