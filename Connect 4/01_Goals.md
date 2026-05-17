### Connect 4
Today we are going to make a simple version of 2048, made with Python.

Connect 4 is a game where to people take turns placing a tile into a column. The tile goes all the way down to the next free space in the column. The goal of this game is to get four tiles in a row, either vertically, horizontally, or diagonally

There are several things that need to happen to make a functioning 2049.

1. Display the board  
   If you can't display the board, no one will know where any tiles are.
2. Accept an input  
   This allows the players to place tiles. This makes the game function
3. Move the tiles down  
   Without this, it wouldn't really take any strategy to win, and you could always block someone.
4. Swap turns  
   Without this, only one player can play, making them win 100% of the time
5. Detect wins  
   You need to make sure that the player doesn't loose, but its more complected that checking if the board is full, because sometimes moves are still possible.

At the end of this tutorial, you will be able to do all of these things and play connect 4!
