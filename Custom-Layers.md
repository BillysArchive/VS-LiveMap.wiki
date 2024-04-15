You have the ability to add your own custom layers. Each layer is a json file that contains markers to be displayed.

### Object

| key      | type              | default | description                                                                                             |
|----------|-------------------|---------|---------------------------------------------------------------------------------------------------------|
| id       | string            | `null`  | **(required)** Unique id for the layer                                                                  |
| label    | string            |         | **(required)** Display name of the layer. This will appear in the control box to toggle it's visibility |
| interval | number            | '300'   | How often to update the layer's markers (in seconds)                                                    |
| hidden   | boolean           | 'false' | Whether the layer is hidden by default in the control box                                               |
| options  | [[Layer Options]] |         | Customizable layer options                                                                              |
| markers  | [[Marker Types]]  |         | The array of markers to display in the layer                                                            |

### Example

Sample green circle at world center with radius of 20 blocks.

```json
{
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

### What it looks like

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/2398dddd-7894-4bb2-ab04-e7dd82dad42e)
