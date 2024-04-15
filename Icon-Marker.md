The circle marker is used to draw circles on the map.

## Icon

| key     | type                                     | default  | description                                                               |
|---------|------------------------------------------|----------|---------------------------------------------------------------------------|
| type    | string                                   | `'icon'` | **(required)** Type identifier for marker                                 |
| id      | string                                   | `null`   | **(required)** Unique id for the the icon                                 |
| point   | [[Point]]                                | `null`   | **(required)** Absolute world coordinate for icon (not relative to spawn) |
| options | [Icon Options](Icon-Marker#icon-options) | `null`   | Optional settings for the icon                                            |
| tooltip | [[Tooltip Options]]                      | `null`   | Optional tooltip settings for the icon                                    |
| popup   | [[Popup Options]]                        | `null`   | Optional popup settings for the icon                                      |

## Icon Options

| key                 | type      | default         | description                                                                                                                                                                                                                                                                                                                                           |
|---------------------|-----------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| title               | string    | `''`            | Text for the browser tooltip that appear on marker hover (no tooltip by default). Useful for [accessibility](https://leafletjs.com/examples/accessibility/#markers-must-be-labelled)                                                                                                                                                                  |
| alt                 | string    | `'Marker'`      | Text for the alt attribute of the icon image. Useful for [accessibility](https://leafletjs.com/examples/accessibility/#markers-must-be-labelled)                                                                                                                                                                                                      |
| iconUrl             | string    | `null`          | **(required)** The URL to the icon image (absolute or relative to your map url)                                                                                                                                                                                                                                                                       |
| iconRetinaUrl       | string    | `null`          | The URL to a retina sized version of the icon image (absolute or relative to your map url). Used for Retina screen devices                                                                                                                                                                                                                            |
| iconSize            | [[Point]] | `null`          | Size of the icon image in pixels                                                                                                                                                                                                                                                                                                                      |
| iconAnchor          | [[Point]] | `null`          | The coordinates of the "tip" of the icon (relative to its top left corner). The icon will be aligned so that this point is at the icon's geographical location. Centered by default if size is specified                                                                                                                                              |
| rotationAngle       | number    | `0`             | Rotation angle, in degrees, clockwise                                                                                                                                                                                                                                                                                                                 |
| rotationOrigin      | number    | `bottom center` | The rotation center, as a [transform-origin](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-origin) CSS rule                                                                                                                                                                                                                              |
| popupAnchor         | [[Point]] | `[0, 0]`        | The coordinates of the point from which popups will "open", relative to the icon anchor                                                                                                                                                                                                                                                               |
| tooltipAnchor       | [[Point]] | `[0, 0]`        | The coordinates of the point from which tooltips will "open", relative to the icon anchor                                                                                                                                                                                                                                                             |
| shadowUrl           | string    | `null`          | The URL to the icon shadow image. If not specified, no shadow image will be created                                                                                                                                                                                                                                                                   |
| shadowRetinaUrl     | string    | `null`          | The URL to a retina sized version of the icon shadow image. Used for Retina screen devices                                                                                                                                                                                                                                                            |
| shadowSize          | [[Point]] | `null`          | Size of the shadow image in pixels                                                                                                                                                                                                                                                                                                                    |
| shadowAnchor        | [[Point]] | `null`          | The coordinates of the "tip" of the shadow (relative to its top left corner) (the same as iconAnchor if not specified)                                                                                                                                                                                                                                |
| className           | string    | `''`            | A custom class name to assign to both icon and shadow images. Empty by default                                                                                                                                                                                                                                                                        |
| crossOrigin         | boolean   | `false`         | Whether the crossOrigin attribute will be added to the tiles. If a String is provided, all tiles will have their crossOrigin attribute set to the String provided. This is needed if you want to access tile pixel data. Refer to [CORS Settings](https://developer.mozilla.org/en-US/docs/Web/HTML/CORS_settings_attributes) for valid String values |
| zIndexOffset        | number    | `0`             | By default, icons z-index is set automatically based on its latitude. Use this option if you want to put the marker on top of all others (or below), specifying a high value like 1000 (or high negative value, respectively)                                                                                                                         |
| opacity             | number    | `1.0`           | The opacity of the icon                                                                                                                                                                                                                                                                                                                               |
| riseOnHover         | boolean   | `false`         | If true, the icon will get on top of others when you hover the mouse over it                                                                                                                                                                                                                                                                          |
| riseOffset          | number    | `250`           | The z-index offset used for the riseOnHover feature                                                                                                                                                                                                                                                                                                   |
| pane                | string    | `markerPane`    | Map pane where the icon will be added                                                                                                                                                                                                                                                                                                                 |
| shadowPane          | string    | `shadowPane`    | Map pane where the icons shadow will be added                                                                                                                                                                                                                                                                                                         |
| keyboard            | boolean   | `true`          | Whether the marker can be tabbed to with a keyboard and clicked by pressing enter                                                                                                                                                                                                                                                                     |
| draggable           | boolean   | `false`         | Whether the icon is draggable with mouse/touch or not                                                                                                                                                                                                                                                                                                 |
| autoPan             | boolean   | `false`         | Whether to pan the map when dragging this icon near its edge or not                                                                                                                                                                                                                                                                                   |
| autoPanPadding      | [[Point]] | `[50, 50]`      | Distance (in pixels to the left/right and to the top/bottom) of the map edge to start panning the map                                                                                                                                                                                                                                                 |
| autoPanSpeed        | number    | `10`            | Number of pixels the map should pan by                                                                                                                                                                                                                                                                                                                |
| autoPanOnFocus      | boolean   | `true`          | When true, the map will pan whenever the icon is focused (via e.g. pressing tab on the keyboard) to ensure the icon is visible within the map's bounds                                                                                                                                                                                                |
| bubblingMouseEvents | boolean   | `true`          | When true, a mouse event on this icon will trigger the same event on the map                                                                                                                                                                                                                                                                          |
| interactive         | boolean   | `true`          | If false, the icon will not emit mouse events and will act as a part of the underlying map                                                                                                                                                                                                                                                            |
| pane                | string    | `'overlayPane'` | By default the icon will be added to the map's [overlay pane](https://leafletjs.com/reference.html#map-overlaypane). Overriding this option will cause the icon to be placed on another pane                                                                                                                                                          |
| attribution         | string    | `null`          | String to be shown in the attribution control                                                                                                                                                                                                                                                                                                         |

## Icon Example

Sample of a spawn icon.

```json
{
  "id": "example_spawn",
  "label": "Example Spawn",
  "markers": [
    {
      "type": "icon",
      "id": "spawn_icon",
      "point": [512000, 512000],
      "options": {
        "iconUrl": "images/spawn.png",
        "iconSize": [16, 16],
        "iconAnchor": [8, 8]
      },
      "tooltip": {
        "content": "Spawn",
        "direction": "top",
        "offset": [0, -8]
      }
    }
  ]
}
```

## What it looks like

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/7b763b8b-9fde-4389-9b0d-c39279d320cf)
