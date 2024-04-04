The circle marker is used to draw circles on the map.

### Object

| key| type | description|
|-----|-----|-----|
| type | string | type identifier for marker `circle` |
| point | PointTuple | |
| options | CircleOptions | |
| tooltip | TooltipOptions | |
| popup | PopupOptions | |

### Example
Sample green circle at world center with radius of 20 blocks.

```json
{
  "type": "circle",
  "point": [512000, 512000],
  "options": {
    "radius": 20,
    "color": "#00FF00"
  },
  "tooltip": {
    "content": "Tooltip text",
    "direction": "top"
  }
}
```

### What it looks like

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/1944e32d-6a32-4b50-906b-0b3d8cf3372a)

