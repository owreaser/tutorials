### Updating the Board
As you may have noticed, currently the board doesn't change when the user inputs something. To change that, we can either use a bunch of variables, or a list. Both options are shown below.
```python3
# Variables:
board1 = "1"
board2 = "2"
board3 = "3"
board4 = "4"
board5 = "5"
board6 = "6"
board7 = "7"
board8 = "8"
board9 = "9"

# List:
board = [
    "1", "2", "3",
    "4", "5", "6",
    "7", "8", "9"
]
```
As you can see, the list is way more compact

With the list, the counting starts at zero, so `board[1]` would be equal to 2, even though it seems like it should be 1. With the way the board is defined in the code, it looks like it would correspond to the actual board in that order, however the keypad/numpad (left to right, top to bottom) goes 7-9, 4-6, 1-3, so actually it is slightly off, although it won't really matter in the long run.

To implement these numbers into the board, it is somewhat tedious but not very complected. You can just "add" the board index to the board. Make sure you remove the space where the tile should go, if you didn't it would make the board look wider on the lines where there is a tile placed.
```python3
# Notice how the index for the board list is the corresponding key on the keypad/numpad minus one
print(" " + board[6] + " I " + board[7] + " I " + board[8])
print("---+---+---")
print(" " + board[3] + " I " + board[4] + " I " + board[5])
print("---+---+---")
print(" " + board[0] + " I " + board[1] + " I " + board[2])
```
Now, to fully make it update, we just need to add this to the previous code, and make sure to change the board to the tile. We can just use the user input. However doing something like what is shown below doesn't work.
```python3
position = input("Where do you want to put your tile? ")
board[position - 1] = "X"
```
This will just give an error. This is because an input is a `string`, and you can't do math with a string as strings can be any type of text. It has to be either an `integer` or a `float`. Floats are decimals, and can't be used to index a list, because you can't go to the 3.14-th index of a list. So we will have to use an integer.

Luckily, there is a very easy way to convert a string to an integer in python. We can just use the `int` function. Doing something like shown below should work, at least better than above.

Remember, the minus one is just because list indexes start at 0 instead of 1.
```python3
position = input("Where do you want to put your tile? ")
board[int(position) - 1] = "X"
```
Here is the full code so far with a working input. If you made your own board design, try to change this code to make it be that instead.
```python3
board = [
  "1", "2", "3",
  "4", "5", "6",
  "7", "8", "9"
]

while True:
  position = input("Where do you want to put your tile? ")

  if position in ["1", "2", "3", "4", "5", "6", "7", "8", "9"]:
    board[int(position) - 1] = "X"
  else:
    print("Invalid input!")

  print(" " + board[6] + " I " + board[7] + " I " + board[8])
  print("---+---+---")
  print(" " + board[3] + " I " + board[4] + " I " + board[5])
  print("---+---+---")
  print(" " + board[0] + " I " + board[1] + " I " + board[2])
```
As you may notice, only Xs are being played. That means we need to implement a way to cycle turns between X and O. Luckily, that is very simple. We just need a new `turn` variable to keep track of which turn it is, and change the board to the turn instead of just `X`. We can also use a simple if/else statement to alternate the turn. This should go inside the `if position in ...` so that if someone inputs an invalid number then it doesn't change the turn.
```python3
# This will go outside of the for loop so that it doesn't get reset every turn
turn = "X"

# This will stay inside the while loop and if statement
board[int(position) - 1] = turn

if turn == "X":
  turn = "O"
else:
  turn = "X"
```
Fully implemented, it will look something like this:
```python3
turn = "X"
board = [
  "1", "2", "3",
  "4", "5", "6",
  "7", "8", "9"
]

while True:
  position = input("Where do you want to put your tile? ")

  if position in ["1", "2", "3", "4", "5", "6", "7", "8", "9"]:
    board[int(position) - 1] = turn
    if turn == "X":
      turn = "O"
    else:
      turn = "X"
  else:
    print("Invalid input!")

  print(" " + board[6] + " I " + board[7] + " I " + board[8])
  print("---+---+---")
  print(" " + board[3] + " I " + board[4] + " I " + board[5])
  print("---+---+---")
  print(" " + board[0] + " I " + board[1] + " I " + board[2])
```
It would also help if it printed out who's turn it is, because that could potentially cause some confusion. We can do this with a print statement that uses the `turn` variable to determine which turn it is. It should look something like this:
```python3
print("It is " + turn + "\'s turn!")
```
Notice how the backslash is escaping the quotation mark. This isn't needed because the outside is using double quotes, however if they were single quotes, it would think the string ends and get confused about what the `s turn!` was there for, as it is no longer in a string.

Now, we run into another problem. Someone can overwrite another player's tile. To fix this, we just need to check if the board's position isn't `X` or `O`. We can do this with a simple if statement, as seen below:
```python3
if board[int(position) - 1] != "X" or board[int(position) - 1] != "O":
  print("Valid input!")
```
We can also utilize `in` again. That makes it so that we don't need to write `board[int(position) - 1]` twice in the if statement.
```python3
if board[int(position) - 1] not in ["X", "O"]:
  print("Valid input!")
```
Implementing that into the main program should make it so that you can no longer place a tile on an already occupied space. It should look something like this when fully added:
```python3
turn = "X"
board = [
  "1", "2", "3",
  "4", "5", "6",
  "7", "8", "9"
]

while True:
  print("It is " + turn + "\'s turn!")
  position = input("Where do you want to put your tile? ")

  if position in ["1", "2", "3", "4", "5", "6", "7", "8", "9"]:
    if board[int(position) - 1] not in ["X", "O"]:
      board[int(position) - 1] = turn
      if turn == "X":
        turn = "O"
      else:
        turn = "X"
    else:
      print("That space is already occupied!")
  else:
    print("Invalid input!")

  print(" " + board[6] + " I " + board[7] + " I " + board[8])
  print("---+---+---")
  print(" " + board[3] + " I " + board[4] + " I " + board[5])
  print("---+---+---")
  print(" " + board[0] + " I " + board[1] + " I " + board[2])
```
