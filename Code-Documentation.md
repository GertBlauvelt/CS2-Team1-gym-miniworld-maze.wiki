***This was written in a google doc originally, so that formatting is slightly very wonky in places, and there are missing images.***

Code (Rowan & Gerrit):
Overall Structure of Code:
The code starts by importing numpy and math from the outerworld. A few other things are imported from game’s files, including information on rooms and environments, the image frame, meshes, box, key, & ball commands, and color names.
	The environment is then created, with two small rooms, 1 larger room, and a very small room with a hole in the middle. After that, the rooms are connected, and the rows of duckies are placed to form the “maze”. Once the duckies are placed, the rest of the objects and the agent are placed.


Code Added On:
	This code is biulding off of the already existing environment Threerooms. As the name suggests, there are 3 original rooms (room0, room1, room2), and room0 is the biggest room with room1 and room2 branching off. We changed the layout slightly by adding a third smaller room (self.room3 connecting to room0).
	Self.room3 ended up being the slime hole that the player dies in. The slime coloring is a floor texture that was added when making the room in the “def _gen_world(self):” part of the code. To make it so that the player falls in and restart, the line of code highlighted in blue was added in the “def step(self, action). The code basically says that if the agent’s position is inside self.room3, then the game is done (startover) and there won’t be any reward (lose).
	
	Another part that was added on was the Duckie Maze in “def _gen_world(self):”. There are 3 lines of Duckies and two of which are two lines of duckies stacked on top of each other, and the first one at the starting position has one layer of Duckies. The example shows the middle line of Duckies. I used a for loop to create each layer/line of Duckies. The outer layer is the for loop and specifies the variable (i) and range of the variable (in this case 1 to 10). The inside layer consists of placing the object, and specifying object positions. In self.place_entity(), I specified that the object is a mesh that is a duckie with a height of 0.6. The position is specified by putting coordinates in (x, z, y), and this is where the for loop is used. For this middle line of duckies I wanted it to be in a vertical line. This means that the y position will increase by 0.5 for every new duck placed per iteration s(tarting form 0.5*i and ending at 10*i). X is the horizontal position, and y is the height of the positon. 
		
The starting position is fixed instead of randomized, and it is coded in “def _gen_world(self):”. It basically places the agent in room 0, at the coordinates/range of coordinates specified.


Image:
	The image was made very simply by taking the pre-existing image in the room we based the maze off of, and replacing the texture file it referenced. The image chosen was the Putney School logo, and the text file required “_1” at the end of the name for miniworld to recognize it when loading.

Objects:
All of the objects are placed randomly throughout the level using the command
self.place_entity()	
The required objects fall roughly into three categories: boxes, spheres, and neither. The green and purple boxes use the already-in-the-code command self.place_entity(Box(color=’color’)). The blue sphere follows the same pattern, using the very similar  presupplied self.place_entity(Ball(color=’color’))
	All other objects were created using:
self.place_entity(MeshEnt
(mesh_name=’mesh name’,
height = ‘height in meters’,
static = True))
This was used for the duckie ‘duckie’, the “dinosaur” ‘office_chair’, and the random object ‘tree’. These objects get placed randomly each time the world loads. The static line was tested as both true and false, with no noteworthy differences, and sometimes a few errors, so they were all left on True.
	We chose to use an office chair as our dinosaur. One of the other teams was making progress in triangulating a dinosaur and loading it in gym miniworld, but never succeeded. Since that team seemed to be running into issues, we chose to take the easy way out, and go with the symbolic dinosaur that is the included default office chair model. The chair depicted follows the design language of older and cheaper office chairs, and can, in that sense be described as a “dinosaur”. For the random object, we chose a 1 meter bonsai tree, with no justification, since then it wouldn’t really be random, would it?