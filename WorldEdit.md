### Remember, always use backslashes "\\" instead of slashes "/" or the commands wont work!

To get the WorldEdit wand, just do \\\wand or grab a wooden axe from your inventory

## How to set a selection
When you right-click the first time, it sets your first corner of the selection where your feet are. It doesnt matter where you are looking when you right click, the position will always be set at your feet. All of the other times you right click after that, it will set your second corner at your feet. If you want to replace your first corner, just type "\\clear" to clear your selection, then the next right-click you do after that will set your first corner.

## Filling an area with blocks and how to get Block IDs
Once you have both of your points selected, you can do "\\\set" and then the numeric id of the block that you want to set it to. You can find the numeric id's on the Minecraft Wiki, just make sure you use the Bedrock Edition ID and not the Java Edition ID. A good place to find the block ID for what you want is "https://minecraft-ids.grahamedgecombe.com/" because you can search for the block ID. For example, if you want to set it with slime, you would do \\set 165 0 because that is the block id for slime, and the 0 is because it is the only block data it has. If you want to set it with something like concrete or wool, you will need that second number to change the color, or else it will always be white. An example of this is \\set 35 5 to set it to lime wool because wool has a block id of 35, and the block data ("color") is 5, which makes it lime. You will know you need to use the second number when the block id is 35:5 or 251:8.

## Making a line
To make a line, just do "\\\line" and then the numeric ID like when filling an area. To set a line, the syntax is "\\\line [block_id] [block_data]" kind of like the \\\set command.

## Making Circles and Spheres
To make a sphere, the command is "\\\sphere [block_id] [block_data] [radius]", and to make a circle, the command is "\\\circle [block_id] [block_data] [radius]" The radius is the distance from the center that the circle or sphere is.
### **NOTE: The larger sphere you make, the longer it will take to build, because it places 20 blocks per second**