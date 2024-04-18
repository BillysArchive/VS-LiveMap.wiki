A point represents x and y screen pixels or x and z block coordinates on the map. These points are used to abstract away the internals of block to screen to world coordinate conversions.

## Point

There are three supported ways to write a point in json for LiveMap

The first way is the preferred way. It is short and to the point, which allows for smaller json file sizes to save on bandwidth.

```json
[0, 0]
```

The next is more descriptive, letting you specify the x and z coordinates with keys. The x and z coordinates represent block coordinates in your world.

```json
{
  "x": 0,
  "z": 0
}
```

Lastly is the Leaflet format which is the same as above, except it uses x and y as the keys to represent the screen pixel axis.

```json
{
  "x": 0,
  "y": 0
}
```

Any of the above can be used anywhere a point is expected (world block coordinate, screen pixel offset/anchor, etc.)
