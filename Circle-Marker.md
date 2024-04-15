The circle marker is used to draw circles on the map.

## Circle

| key     | type                                           | default    | description                                                               |
|---------|------------------------------------------------|------------|---------------------------------------------------------------------------|
| type    | string                                         | `'circle'` | **(required)** Type identifier for marker                                 |
| id      | string                                         | `null`     | **(required)** Unique id for the icon                                     |
| point   | [[Point]]                                      | `null`     | **(required)** Absolute world coordinate for icon (not relative to spawn) |
| options | [Circle Options](Circle-Marker#circle-options) |            |                                                                           |
| tooltip | [[Tooltip Options]]                            |            |                                                                           |
| popup   | [[Popup Options]]                              |            |                                                                           |

## Circle Options

| key    | type   | default | description                     |
|--------|--------|---------|---------------------------------|
| radius | number | `10`    | Radius of the circle, in meters |

More options:

* [[Path Options]]
* [[Interactive Layer Options]]
* [[Layer Options]]

## Circle Example

Sample green circle at world center with radius of 20 blocks.

```json
{
  "id": "example_marker",
  "label": "Example Circle",
  "markers": [
    {
      "type": "circle",
      "id": "unique_id_001",
      "point": [
        512000,
        512000
      ],
      "options": {
        "radius": 20,
        "color": "#00FF00"
      },
      "tooltip": {
        "content": "This is a green circle",
        "direction": "top",
        "offset": [
          0,
          -20
        ]
      }
    }
  ]
}
```

## What it looks like

![image](https://github.com/BillyGalbreath/VS-LiveMap/assets/332527/4a9f276a-d6ef-41e7-b6a0-0aff080337b1)
