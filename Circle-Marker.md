The circle marker is used to draw circles on the map.

### Object

| key| type | default | description |
|-----|-----|-----|-----|
| type | string | `'circle'` | type identifier for marker |
| point | PointTuple | | |
| options | [[Circle Options]] | | |
| tooltip | [[Tooltip Options]] | | |
| popup | [[Popup Options]] | | |

### Example
Sample green circle at world center with radius of 20 blocks.

```json
{
  "label": "Example",
  "markers": [
    {
      "type": "circle",
      "point": [512000, 512000],
      "options": {
        "radius": 20,
        "color": "#00FF00"
      },
      "tooltip": {
        "content": "This is a green circle",
        "direction": "top",
        "offset": [0,-20]
      }
    }
  ]
}
```

### What it looks like

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/4a9f276a-d6ef-41e7-b6a0-0aff080337b1)