# Four core parts
## 1. Main

The main function (file `main.cpp`) loads SDL library, creates a window, then loads the map and the subgame environment. Finally, it runs the event loop.

## 2. The map

The map class (file `map.cpp`) loads the map files, loads the subgame environment and draws the nodes into the window. It also provides an API for moving, removing, adding nodes.

## 3. The subgame environment

The subgame environment class (file `subgame_env.cpp`) is in charge of all lua API functions. It loads the subgame init.lua file.

## 4. The event loop

The event loop waits for events (example: key pressed). If an event happens, it calls the appropriate callback.

# The nodes mechanism

The nodes mechanism is very important to understand to create subgames.

The map is an array of nodes, defined in the map files (width, height, initial nodes, displayed nodes, etc). A node is a square in this array.

The different nodes are registered by the subgame `init.lua` file by using the `upsilon.register_node` API function.