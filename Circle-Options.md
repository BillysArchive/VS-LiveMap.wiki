Options for drawing circles on the map.

### Object

| key| type | default | description |
|-----|-----|-----|-----|
| radius | number | `10` | Radius of the circle, in meters |

More options:
* [[Path Options]]
* [[Interactive Layer Options]]
* [[Layer Options]]
* [[Tooltip Options]]
* [[Popup Options]]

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
        "direction": "top"
      }
    }
  ]
}
```

### What it looks like

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/1944e32d-6a32-4b50-906b-0b3d8cf3372a)

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/f73aea45-e89f-43f0-b44e-0b35a036f077)
