# Tile class

The tile class object that represent single tile on the map
The properties of the object is the coordinates and the [power](https://github.com/hvuhsg/ClientWars/wiki/Power).
In addition the tile class provide you useful info like the owner of the tiles and the neighbors



```python
# The propertis of tile
tile = Tile(...)

tile.coordinates() # -> return the (x,y) coordinates of the tile
tile.x # -> the tile x coordinates (int value)
tile.y # -> the tile y coordinates (int value)
tile.left # -> return the coordinates of the left neighbor tile. (int x, int y)
tile.right # -> return the coordinates of the right neighbor tile. (int x, int y)
tile.up # -> return the coordinates of the up neighbor tile. (int x, int y)
tile.down # -> the coordinates of the down neighbor tile. (int x, int y)
tile.power # -> the power of the tile
```