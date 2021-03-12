Start off by including the engine into your main file `inc:engine`<br>
Next we are going to add the function for the player! `function player{( )}`<br>
Now we are going to add a color and shape [images for sprites will be added soon] `function player{( draw[square, green] )}`<br>
When we think of a player in a 2D spaces, we usually think of gravity! So we are going to need to add gravity to the actual function! `function player{( draw[square, green, gravity] width:50 height:50 gravity:floor )}`<br>
Now that we added gravity, we need to add **FLOORS** `function ground{( draw[rectangle, black] width:1000 height:20 floor )}`<br>
If you noticed, after the drawing function there is a floor string, that is defining an extra variable that the function is. [Defining it as a floor]<br><br>
Now we have to go to the X and Y coords.`ground(x,0,y,-500) player(x,0,y,0)`<br>
Now you have created a basic platformer! (View the “viewport” wiki page for camera functions!)<br><br><br>
At the end it should look like this:<br><br><br>inc:engine<br><br>function player{(<br> ⠀ draw[square, green, gravity] width:50 height:50 gravity:floor<br>)}<br><br>function ground{(<br> ⠀draw[rectangle, black] width:1000 height:20 floor<br>)}<br><br>ground(x,0,y,-500) player(x,0,y,0)<br><br>
## Now we are done!