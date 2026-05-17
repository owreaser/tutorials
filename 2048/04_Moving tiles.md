### Moving the Tiles
Now, we need to move the tiles when the user inputs something.

Moving in 2048 is essentially three steps:
1. Move
2. Merge
3. Move

It first moves everything as far as it can. Then, it merges them. Then, just in case, it moves the tiles again.

Lets say you had a board like this:
```
+----+----+----+----+
|    |    |2   |    |
+----+----+----+----+
|    |4   |2   |16  |
+----+----+----+----+
|    |8   |16  |4   |
+----+----+----+----+
|4   |2   |4   |16  |
+----+----+----+----+
```
Now lets say the player went up.

The first thing that would need to happen is everything would move up. The board would then look like this:
```
+----+----+----+----+
|4   |4   |2   |16  |
+----+----+----+----+
|    |8   |2   |4   |
+----+----+----+----+
|    |2   |16  |16  |
+----+----+----+----+
|    |    |4   |    |
+----+----+----+----+
```
Next, we would need to merge any tiles that need to be merged. In this case, it is only the twos.
```
+----+----+----+----+
|4   |4   |4   |16  |
+----+----+----+----+
|    |8   |    |4   |
+----+----+----+----+
|    |2   |16  |16  |
+----+----+----+----+
|    |    |4   |    |
+----+----+----+----+
```
Now, as you can see, there is a gap. To fix this, we need to move everything up once more.
```
+----+----+----+----+
|4   |4   |4   |16  |
+----+----+----+----+
|    |8   |16  |4   |
+----+----+----+----+
|    |2   |4   |16  |
+----+----+----+----+
|    |    |    |    |
+----+----+----+----+
```
Lets start with making the algorithm that moves the board up.

To do the move, we would need to start one from the top of the board and check if the tile above it is a zero. If it is, then we replace that tile with the current tile, one from the top. Then, we do this with the next tile down, and then one more time. We will have to repeat this three times to ensure that if there is a tile at the very top, it moves all the way to the bottom, because they can all only move down once per loop.

We can start with the loops:
```python3
for i in range(3): # Loop 3 times so that it can go all the way down
  for j in range(3): # Loop 3 times so that it goes through the entire column
    # Move up code
```
Now, we need to check if the tile at the row `j` has an empty space below it. Assuming we are in the first column, the check can look something like this:
```python3
if board[4 * j] == 0:
  board[4 * j] = board[4 * (j + 1)]
  board[4 * (j + 1)] = 0
```
The reason we are multiplying `j` by four is that `j` is referring to the row, and rows increment by 4 because of how we set up the prints.

This is a pretty simple merge, however it only works for the first column. We can easily adapt this to the other 3 by adding 1, 2, or 3 to the board index. Or, we can simplify this even further by adding another for loop that goes from 0-3, and adding that to the index.
```python3
for i in range(3): # Loop 3 times so that it can go all the way down
  for j in range(3): # Loop 3 times so that it goes through the entire column
    for k in range(4): # loop 4 times so that it goes through all of the columns
      if board[4 * j + k] == 0:
        board[4 * j + k] = board[4 * (j + 1) + k]
        board[4 * (j + 1) + k] = 0
```
Now, to do the merge, we just have to loop through everything once. We go through all of the rows and check if the tile above it is equal to the tile itself, and if it is, then it sets the top one to two times itself and the bottom one to 0.
```python3
for j in range(3): # Loop 3 times so that it goes through the entire column
  for k in range(4): # loop 4 times so that it goes through all of the columns
    if board[4 * j + k] == board[4 * (j + 1) + k]:
      board[4 * j + k] = board[4 * j + k] * 2
      board[4 * (j + 1) + k] = 0
```
Now, we just need to move everything up again.

All in all, to move up, the code looks like this:
```python3
# Move
for i in range(3):
  for j in range(3):
    for k in range(4):
      if board[4 * j + k] == 0:
        board[4 * j + k] = board[4 * (j + 1) + k]
        board[4 * (j + 1) + k] = 0

# Merge
for j in range(3):
  for k in range(4):
    if board[4 * j + k] == board[4 * (j + 1) + k]:
      board[4 * j + k] = board[4 * j + k] * 2
      board[4 * (j + 1) + k] = 0

# Move
for i in range(3):
  for j in range(3):
    for k in range(4):
      if board[4 * j + k] == 0:
        board[4 * j + k] = board[4 * (j + 1) + k]
        board[4 * (j + 1) + k] = 0
```
You can try out moving up with the same board as in the example here:
```python3
board = [0, 0, 2, 0, 0, 4, 2, 16, 0, 8, 16, 4, 4, 2, 4, 16]

def boardDisplay(number):
  return (str(board[number]) + " " * (4 - len(str(board[number])))).replace("0 ", "  ")

while True:
  print("+----+----+----+----+")
  print("|" + boardDisplay(0) + "|" + boardDisplay(1) + "|" + boardDisplay(2) + "|" + boardDisplay(3) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(4) + "|" + boardDisplay(5) + "|" + boardDisplay(6) + "|" + boardDisplay(7) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(8) + "|" + boardDisplay(9) + "|" + boardDisplay(10) + "|" + boardDisplay(11) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(12) + "|" + boardDisplay(13) + "|" + boardDisplay(14) + "|" + boardDisplay(15) + "|")
  print("+----+----+----+----+")

  direction = input("Which direction do you want to go (up, down, left, right)? ").lower()
  while direction not in ["up", "down", "left", "right"]:
    print("Bad input!")
    direction = input("Which direction do you want to go (up, down, left, right)? ").lower()

  if direction == "up":
    # Move
    for i in range(3):
      for j in range(3):
        for k in range(4):
          if board[4 * j + k] == 0:
            board[4 * j + k] = board[4 * (j + 1) + k]
            board[4 * (j + 1) + k] = 0

    # Merge
    for j in range(3):
      for k in range(4):
        if board[4 * j + k] == board[4 * (j + 1) + k]:
          board[4 * j + k] = board[4 * j + k] * 2
          board[4 * (j + 1) + k] = 0

    # Move
    for i in range(3):
      for j in range(3):
        for k in range(4):
          if board[4 * j + k] == 0:
            board[4 * j + k] = board[4 * (j + 1) + k]
            board[4 * (j + 1) + k] = 0
```
To make the code look simpler, we can put the board print and the movement up into functions.
```python3
def printBoard():
  print("+----+----+----+----+")
  print("|" + boardDisplay(0) + "|" + boardDisplay(1) + "|" + boardDisplay(2) + "|" + boardDisplay(3) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(4) + "|" + boardDisplay(5) + "|" + boardDisplay(6) + "|" + boardDisplay(7) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(8) + "|" + boardDisplay(9) + "|" + boardDisplay(10) + "|" + boardDisplay(11) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(12) + "|" + boardDisplay(13) + "|" + boardDisplay(14) + "|" + boardDisplay(15) + "|")
  print("+----+----+----+----+")
```
and...
```python3
def moveUp():
  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * j + k] == 0:
          board[4 * j + k] = board[4 * (j + 1) + k]
          board[4 * (j + 1) + k] = 0

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * j + k] == board[4 * (j + 1) + k]:
        board[4 * j + k] = board[4 * j + k] * 2
        board[4 * (j + 1) + k] = 0

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * j + k] == 0:
          board[4 * j + k] = board[4 * (j + 1) + k]
          board[4 * (j + 1) + k] = 0
```
Now, we need to add movement for the other directions. Luckily, this is simpler than it seems, as we only have to change around a few numbers.

For moving down, we can replace `board[4 * j + k]` with `board[4 * (3 - j) + k]` and `board[4 * (j + 1) + k]` with `board[4 * (2 - j) + k]`.

Moving sideways will require a bit more modifications, however still won't be very hard.

For moving left, we can replace `board[4 * j + k]` with `board[4 * k + j]` and `board[4 * (j + 1) + k]` with `board[4 * k + j + 1]`.

And, for moving right, we can replace `board[4 * j + k]` with `board[4 * k + (3 - j)]` and `board[4 * (j + 1) + k]` with `board[4 * k + (2 - j)]`.

When turned into code, it will look like this:
```python3
board = [0, 0, 2, 0, 0, 4, 2, 16, 0, 8, 16, 4, 4, 2, 4, 16]

def moveUp():
  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * j + k] == 0:
          board[4 * j + k] = board[4 * (j + 1) + k]
          board[4 * (j + 1) + k] = 0

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * j + k] == board[4 * (j + 1) + k]:
        board[4 * j + k] = board[4 * j + k] * 2
        board[4 * (j + 1) + k] = 0

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * j + k] == 0:
          board[4 * j + k] = board[4 * (j + 1) + k]
          board[4 * (j + 1) + k] = 0

def moveDown():
  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * (3 - j) + k] == 0:
          board[4 * (3 - j) + k] = board[4 * (2 - j) + k]
          board[4 * (2 - j) + k] = 0

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * (3 - j) + k] == board[4 * (2 - j) + k]:
        board[4 * (3 - j) + k] = board[4 * (3 - j) + k] * 2
        board[4 * (2 - j) + k] = 0

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * (3 - j) + k] == 0:
          board[4 * (3 - j) + k] = board[4 * (2 - j) + k]
          board[4 * (2 - j) + k] = 0

def moveLeft():
  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + j] == 0:
          board[4 * k + j] = board[4 * k + j + 1]
          board[4 * k + j + 1] = 0

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * k + j] == board[4 * k + j + 1]:
        board[4 * k + j] = board[4 * k + j] * 2
        board[4 * k + j + 1] = 0

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + j] == 0:
          board[4 * k + j] = board[4 * k + j + 1]
          board[4 * k + j + 1] = 0

def moveRight():
  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + (3 - j)] == 0:
          board[4 * k + (3 - j)] = board[4 * k + (2 - j)]
          board[4 * k + (2 - j)] = 0

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * k + (3 - j)] == board[4 * k + (2 - j)]:
        board[4 * k + (3 - j)] = board[4 * k + (3 - j)] * 2
        board[4 * k + (2 - j)] = 0

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + (3 - j)] == 0:
          board[4 * k + (3 - j)] = board[4 * k + (2 - j)]
          board[4 * k + (2 - j)] = 0

def boardDisplay(number):
  return (str(board[number]) + " " * (4 - len(str(board[number])))).replace("0 ", "  ")

def printBoard():
  print("+----+----+----+----+")
  print("|" + boardDisplay(0) + "|" + boardDisplay(1) + "|" + boardDisplay(2) + "|" + boardDisplay(3) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(4) + "|" + boardDisplay(5) + "|" + boardDisplay(6) + "|" + boardDisplay(7) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(8) + "|" + boardDisplay(9) + "|" + boardDisplay(10) + "|" + boardDisplay(11) + "|")
  print("+----+----+----+----+")
  print("|" + boardDisplay(12) + "|" + boardDisplay(13) + "|" + boardDisplay(14) + "|" + boardDisplay(15) + "|")
  print("+----+----+----+----+")

while True:
  printBoard()

  direction = input("Which direction do you want to go (up, down, left, right)? ").lower()
  while direction not in ["up", "down", "left", "right"]:
    print("Bad input!")
    direction = input("Which direction do you want to go (up, down, left, right)? ").lower()

  if direction == "up":
    moveUp()
  elif direction == "down":
    moveDown()
  elif direction == "left":
    moveLeft()
  elif direction == "right":
    moveRight()
```
