Note: This example is also written in the code (approximately from line 407 to 534)


###  
Summary:|
--------|
[Set up the variable](#set-up-the-variable)|
[Set up the exits](#set-up-the-exits)|
[Set up the map types](#set-up-the-map-types)|

   
   
   

# Set up the variable
The variable must be a global variable, it means that the variable name must start with $ for example: "$Maze".  
Then you declare your new maze variable like this:  
```ruby
$Maze = Maze.new
```  
(in this example, we use a variable called $Maze)

   

[Go to the top of the page](#)|
--------|

   
   
   

# Set up the exits
We are going to work with 4 exits (but you can setup more exits): "Right","Down","Left","Up"  

Before setting up the code, use comments to see what are the id of each exit:

```ruby
# 1: "R"
# 2: "D"
# 3: "L"
# 4: "U"
```

Then use the comment to see where the exit leads

```ruby
# 1: "R" GOTO "L"
# 2: "D" GOTO "U"
# 3: "L" GOTO "R"
# 4: "U" GOTO "D"
```

Then replace them by their id

```ruby
# 1: "R" GOTO 3
# 2: "D" GOTO 4
# 3: "L" GOTO 1
# 4: "U" GOTO 2
```

Ok now let's see the syntax:

```ruby
$YourMazeVariable.new_exit(goto,alias)
```

Alias is another name for the exit (because the main name of the exit is his id).  
Using our comments and the syntax, we can now write this:
```ruby
#$Maze is our variable
#the id (not the goto) is automatically set by the program so you don't have (and you can't) precise it

$Maze.new_exit(3,"R") # 1: "R" GOTO 3
$Maze.new_exit(4,"D") # 2: "D" GOTO 4
$Maze.new_exit(1,"L") # 3: "L" GOTO 1
$Maze.new_exit(2,"U") # 4: "U" GOTO 2
```

   

[Go to the top of the page](#)|
--------|

   
   
   

# Set up the map types

This is the informations about the 1st and the 2nd map types.

```ruby
#   1: 
#      name:"Type 1"
#      map_id: 1
#      exits: 1,3
#      mazeEnd: true
#   2: 
#      name:"Type 2"
#      map_id: 5
#      exits: 2,4
#      mazeEnd: false
```

We are going to do the same with the type 3:  
![Map type 3](http://imgur.com/t1JVfah.png)  

```ruby
# The map have four directions "R" / "D" / "L" / "U"
# If you remind in "Set up the exits", those were and are the id:
# -----------
# Id: Alias
# 1: "R"
# 2: "D"
# 3: "L"
# 4: "U"
# -----------

# Also, we don't want to have an end on this map type
# And finaly: we know that the map id (at the bottom right of rpg maker) is 6
# So we've got this :
# -----------
#   3: 
#      name:"Type 3"
#      map_id: 6
#      exits: 1,2,3,4
#      mazeEnd: false
# -----------
```

In the "Set up the exits", we had setup GOTO so for each exit (the word "enter" is more appropriate) we are going to setup the coordinates to teleport the player (the player is teleported from somewhere to the coordinates of the map)
```ruby
#Remember: 
# 1: "R"
# 2: "D"
# 3: "L"
# 4: "U"

#Important: You must use the following syntax
exit_right =  {
                "id"=>1,
                "x"=>15,
                "y"=>9
              }

exit_down =   {
                "id"=>2,
                "x"=>8,
                "y"=>15
              }

exit_left =   {
                "id"=>3,
                "x"=>1,
                "y"=>9
              }


exit_up =     {
                "id"=>4,
                "x"=>8,
                "y"=>1
              }
```

Now we can setup the code for your map type.

```ruby
# In this example we consider that the type 1 and 2 has already been set
#
# -----------
#   3: 
#      name:"Type 3"
#      map_id: 6
#      exits: 1,2,3,4
#      mazeEnd: false
# -----------

$Maze.new_map_type("Type 3", 6, [exit_right,exit_left,exit_up,exit_down], false)
```

:warning: For each exit, you must have only 1 map with only this exit :warning:

For example:

![Map type with one exit](https://imgur.com/eIbNYco.png)

If this map is founded twice, the second map won't be generated because the generator generate them at the end, using the 1st good piece it find.

   

[Go to the top of the page](#)|
--------|