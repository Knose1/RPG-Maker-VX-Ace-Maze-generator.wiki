> In this example we are going to see how to save the maze in the save datas.

# Save datas

First, go in "manage scripts" then find the script called "DataManager".  
In this example the var that contain the maze is "$Maze".  
  
So to add the maze datas in the save you have just to add the following script in the "create save content" definition (approximately from line 208 to line 222).  
```ruby
contents[:maze] = $Maze
```  


# Load datas

GREAT ! You've added the $Maze variable in the content but actually you haven't loaded it.  

To load the datas, go in "DataManager" and add the folowing code in the "extact save content" definition (approximately from line 227 to line 239).
```ruby
$Maze = content[:maze]
```

Reminder: $Maze is the var that contains the maze datas in this example

# Screenshot

![Rpg maker script save](https://i.imgur.com/vDhH3iI.png)