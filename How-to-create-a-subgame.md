# What is an Upsilon subgame ?

Upsilon is a game engine. It provides an API, and it does near nothing if there is nothing to use this API. And the thing which uses this API is called the subgame.

## What does the game engine do ?

The game engine:
- Creates a window
- Provides an API
- Loads the subgame script
- Draws the puzzle
- And will soon print a menu to choose the subgame (for the moment, the subgame name is given as an program argument in command line interface).

## What does the subgame do ?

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

The map folder contains itself many files, which have to be named from "map1.lua" to "mapX.lua", where X is the number of maps (levels) and/or one "map.lua" file which is loaded for each level.  
So, in this folder, you should put:
- Many files "map1.lua", "map2.lua"... if your maps are entirely different for each level
- Many files "map1.lua", "map2.lua"... and a file "map.lua" which contains mutual things
- Only a "map.lua" if it generates automatically the level (for example a random maze), or if there is only one map (for example an empty map).

## The map files

In the map files, you have to fill a `map` table, with these keys and corresponding values:
- `background` : background texture. Tip: you can also use RGB(red, green, blue) to make a RGB color. Default: RGB(255,255,255).
- `pos_x`, `pos_y` : the horizontal and vertical pos of the displayed map. This is only useful if the real map is bigger than the displayed map. Default: 0
- `displayed_x`, `displayed_y` : the number of displayed nodes. It can't be greater than the map width/height. Default: width, height.
- `nodes` : The nodes table, in the format nodes[y][x]. It cannot be empty ans has no default value.

Example of map definition:
```lua
map.background = RGB(255,0,0) -- Red background
map.displayed_x = 5 -- 5x5 nodes displayed
map.displayed_y = 5
map.pos_x = 1 -- Center the map
map.pos_y = 1
-- 7x7 nodes map. Note: the nodes "wall", "tree" and "house" have to be registered in the init.lua file
map.nodes = {
{"wall", "wall", "wall", "wall",  "wall", "wall", "wall"},
{"wall", "none", "none", "none",  "none", "none", "wall"},
{"wall", "none", "tree", "tree",  "tree", "none", "wall"},
{"wall", "none", "tree", "house", "tree", "none", "wall"},
{"wall", "none", "tree", "tree",  "tree", "none", "wall"},
{"wall", "none", "none", "none",  "none", "none", "wall"},
{"wall", "wall", "wall", "wall",  "wall", "wall", "wall"}
}
```

## The subgame script

The subgame lua script is the init.lua file in the subgame folder.

It registers nodes, actions on callbacks, etc.