Note: This example is also written in the code (approximately from line 407 to 534)


###  
Summary:|
--------|
[Set up the variable](#set-up-the-variable)|
[Set up the exits](#set-up-the-exits)|
[Set up the map types (coming soon)](#set-up-the-map-types)|

   
   
   

# Set up the variable
The variable must be a global variable, it mean that the variable name must start with $ for example: "$Maze".  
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

Then use the comment to see where the exit lead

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

Alias is another name for the exit (because the main name of the exit is his id)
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

``````

   

[Go to the top of the page](#)|
--------|