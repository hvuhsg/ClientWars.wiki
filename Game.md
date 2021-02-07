# Game class

# the main object of the library

### Example code with explanations

```python3
game = Game("<token>")

def turn(game: Game):
    """
    the function that run every turn of the game
    """
    conquers = game.conquerable_tiles()
    """
    The method conquerable_tiles return's list of per of neighbors tiles when your tile has more power
    >>> conquers
    >>> [(your_tile, enemy_tile), ...]
    """
    if not conquers:
        print("No conquers")
        return  # Here you can move reinforcements to the outside tiles for example

    game.move(conquers[0][0], conquers[0][1]) # receive source tile, and dst tile. and the power to tranfer. attack or transfer power between tiles
    print("Conquer", conquers[0][1])

# config the function to be called every turn
game.set_turn_method(turn_method=turn) 

# start the game
game.run() 
```



### Help methods of game object
```python3
game = Game(token)

game.weakest_tile() # -> return the weakest tile you can attack

game.neighbors(tile: Tile) # -> return tuple of the neighbors tile objects

game.touching_ally(tile: Tile) # -> return neighbors which belong to you

game.attackable_tiles() # -> return the tiles you can attack


game.conquerable_tiles() # -> List[Tuple[Tile, Tile]] (first tile is your tile and second tile is enemy tile)
# return list of pars of tiles which one of them is your tile and the other one is the enemy tile (your tile always have more power)
```