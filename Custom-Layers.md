<img src="https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/2398dddd-7894-4bb2-ab04-e7dd82dad42e" width="300" align="right" alt="Example json is at the bottom of the page" title="Example json is at the bottom of the page">

You have the ability to add your own custom layers. Each layer is a json file that contains markers to be displayed on the map.

Layer json files are location in `ModConfig/world-id/LiveMap/web/data/markers/` and each layer will need an entry in `ModConfig/world-id/LiveMap/web/data/settings.json`. The entry will be the layer's filename without the .json extension.

Example of three layers (players.json, spawn.json, and claims.json) in the layers array in settings.json would look like this:

```json
{
  "markers": [
    "players",
    "spawn",
    "claims"
  ]
}
```

> [!NOTE]
> The order in the array is their order in the control list

See the [[File-Structure]] page to learn more.

<br clear="right"/>

### Custom Layer

| key          | type                                         | default | description                                                                                             |
|--------------|----------------------------------------------|---------|---------------------------------------------------------------------------------------------------------|
| `"id"`       | string                                       | `null`  | **(required)** Unique id for the layer                                                                  |
| `"label"`    | string                                       | `""`    | **(required)** Display name of the layer. This will appear in the control box to toggle it's visibility |
| `"interval"` | number                                       | `300`   | How often to update the layer's markers (in seconds)                                                    |
| `"hidden"`   | boolean                                      | `false` | Whether the layer is hidden by default in the control box                                               |
| `"options"`  | [Layer Options](Custom-Layers#layer-options) | `null`  | Optional settings for the layer                                                                         |
| `"defaults"` | Marker Options                               | `null`  | Optional marker settings to be applied to all markers in the layer                                      |
| `"markers"`  | Markers                                      | `null`  | The array of markers to display in the layer                                                            |

### Layer Options

| key             | type   | default         | description                                                                                                                                                                                    |
|-----------------|--------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `"pane"`        | string | `"overlayPane"` | By default the layer will be added to the map's [overlay pane](https://leafletjs.com/reference.html#map-overlaypane). Overriding this option will cause the layer to be placed on another pane |
| `"attribution"` | string | `null`          | String to be shown in the attribution control                                                                                                                                                  |

### Layer Example

Sample of a layer containing cool shapes.

```json
{
  "id": "cool_shapes_layer",
  "label": "Cool Shapes",
  "interval": 60,
  "hidden": false,
  "options": {
  },
  "markers": [
    {
      "type": "circle",
      "point": [512000, 512000],
      "options": {
        "radius": 50,
        "color": "red"
      }
    },
    {
      "type": "rectangle",
      "points": [[512000, 512000], [512100, 512100]]
    }
  ]
}
```
