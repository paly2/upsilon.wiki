# What is an Upsilon subgame ?

Upsilon is a game engine. It provides an API, and it does near nothing if there is nothing to use this API. And the thing which uses this API is called the subgame.

# What does the game engine do ?

The game engine:
- Creates a window
- Provides an API
- Loads the subgame script
- Draws the puzzle
- And will soon print a menu to choose the subgame (for the moment, the subgame name is given as an program argument in command line interface).

# What does the subgame do ?

The subgame:
- Says to the game engine what textures to use
- Says to the game engine what it has to do when an event occurs
- Says to the game engine where the "nodes" have to be.

# Let's create a subgame !

## What do you need to know to create a subgame ?

You need to:
- have basic knowing in programming
- know the Lua programming language (don't worry, it's one of the easiest programming languages)

That's all !

## Subgame files

The subgame have to be a folder in the subgames folder. *The subgame folder name corresponds to the subgame name.*

In this folder, there have to be at least one file and one folder:
- The init.lua file, which contains the subgame Lua code
- The map folder, which contains maps Lua files

The map folder contains itself many files, which have to be named from "map1.lua" to "mapX.lua", where X is the number of maps (levels).

Tip: you can use only one map file ("map1.lua"), which generates a random map.