## Teleport from a room to another one
1) Add an event (triggered when the player walk on it) on your map
2) Add a script and write `$Maze.maze_teleport(exit_alias)`
3) Replace "exit_alias" by the alias of the exit you've setup (for example "L" for left)

## Check if we are in the entrance room
```ruby
if $Mase.maze_area == 1
     #Do something
end
```

## Check if we are in the exit room
```ruby
# $Mase.maze_exit_id is the exit room id
# $Mase.maze_area is the current room id

if $Mase.maze_area == $Mase.maze_exit_id
     #Do something
end
```

## Get RPGMaker map id
```ruby
mazeMapId = $Mase.maze[$Mase.maze_exit_id]
mapIdRPGMaker = $Mase.mapList[mazeMapId]["id"]
```

## Util for teleportation
```ruby
# 'map_id' is the RPGMaker map id
# 'x' is the x position on the map
# 'y' is the y position on the map
# 'direction' is the direction of the player
# 'fade' is the type of fade to use
teleport_hero(map_id, x=0, y=0, direction=0, fade=0)
```