### 2048
Today we are going to make a simple version of 2048, made with Python.

2048 is a game based on a 4x4 grid with numbers on tiles. They start at twos or fours, however when you merge two of them, they add together to get a larger number. The goal of the game is to get to the 2048 tile, which is harder than it seems. To move, you can either go up, down, left, or right, and then all of the pieces that _can_ move will, so you can't move just one tile individually. After every move, a new tile spawns, and it has a 1/10 chance to be a 4, and a 9/10 chance to be a 2.

There are several things that need to happen to make a functioning 2048.

1. Display the board  
   If you can't display the board, no one will know where any tiles are.
2. Accept an input  
   This allows the player to move the tiles. That is kinda the whole point of the game, so without it, it wouldn't go well.
3. Move and merge the tiles  
   Without this, it wouldn't really be possible to do anything because the tiles wouldn't merge, so it would infinitely fill up the board.
4. Add tiles after a move  
   Without this, the game would not end because there aren't any tiles to block you from moving.
5. Detect losses  
   You need to make sure that the player doesn't loose, but its more complected that checking if the board is full, because sometimes moves are still possible.
6. Polishing the game  
   There are a few things that can be done to make the game better.

At the end of this tutorial, you will be able to do all of these things and play 2048!
