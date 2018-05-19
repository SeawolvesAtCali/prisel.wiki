# Technologies:
## General:
* [prettier](https://github.com/prettier/prettier) JavaScript code formatter
* [Jest](https://facebook.github.io/jest/) JavaScript unit testing
## Server:
* [Socket.io](https://socket.io/) websocket implementation in nodeJS

## Client
Not decided.

# Data structures
## Game board
* an array of size n x m
* Each element in the array represent a tile
* Each road has reference to the next roads, each property has reference to the connected properties. Each road tile has reference to the property tie to this road. (roads cannot be properties)
* Tiles can be accessed using the index or coordinates, each tile also stores its own index and coordinates
* Starting position
* Properties has base price
## Game state:
* Current player
* Game state (started, finished)
* Player has location in the board (x, y)
* Player has direction that he is traveling
* Player has last path travelled, denoted in an array of coordinates [(x1, y1), (x2, y2), (x3, y3)]
* Player has cash value
* Player has index, player can be accessed using index, player also stores its own index
* Property has rent, initial rent is 0
* Property has ownership, denoted by player’s index

# Messages:

# Hosting: 
## Naming convention
* File/Folder name: camelCase
* Function name: camelCase
* Variable name: camelCase
* Class name: CamelCase
* Constants: SNAKE_CASE

# Random things: 
**Update a rent:** find the property tie to the road, traverse to left, and to right of the linked list, update the rent on all connected properties owned by the same owner before th update.


