### Spawning New Tiles
In order to make the game actually progress, we need to spawn new tiles. However, we can't just spawn tiles whenever the player does an input. Lets consider the following situation:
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
If the player goes up, it will register, but nothing will change. If nothing changes, then there shouldn't be a tile spawning.

Actually detecting this is really easy. in the functions that move, we can add a variable that is by default set to false. Then, in the if statements that govern whether or not to move something, we can set the value to true. There is only one issue to this, and that is right now, the move triggers if the one ahead is a zero, and not if they are both zeroes. If they are both zeroes, then nothing changes and it shouldn't spawn a new tile. Luckily, this is a very easy fix.

For the move part of the `moveUp()` function, we can just make the if statements look like this:
```python3
# Old:
if board[4 * j + k] == 0:

# New:
if board[4 * j + k] == 0 and board[4 * (j + 1) + k] != 0:
```
Now, when we add the variable, it should look something like this:
```python3
def moveUp():
  changed = False

  # Move
  if board[4 * j + k] == 0 and board[4 * (j + 1) + k] != 0:
    changed = True

  # Merge
  if board[4 * j + k] == board[4 * (j + 1) + k] and board[4 * j + k] != 0:
    changed = True

  # Move
  if board[4 * j + k] == 0 and board[4 * (j + 1) + k] != 0:
    changed = True
```
Then, at the end of the function, we can return the value of changed.

The next thing we would need to do is spawn a new tile in a random space. For this, we can use the random library, with `import random`.

The first thing we should do is get a list of available spaces. To do this, we can do a simple for loop to check each thing in `board`:
```python3
available = []

for i in range(16):
  if board[i] == 0:
    available.append(i)
```
In python, `.append()` adds a value to the end of a list.

Now that we have a list, we can use `random.choice` to pick a random value from it:
```python3
newTile = random.choice(available)
```
Then, we need to pick a number from one to 10, and then if that number is equal to some other number, say 1, then it should add a 4 instead of a 2. For example:
```python3
if random.randint(1, 10) == 1:
  board[newTile] = 4
else:
  board[newTile] = 2
```
This was way easier than the movement!

One more thing. When the game starts, there are two tiles on the board. However, right now, that isn't the case. Luckily, the fix for this is really easy! We just have to call the `spawnTile` function twice before the game starts.

The full code so far now looks like this:
```python3
import random

board = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

def spawnTile():
  available = []

  for i in range(16):
    if board[i] == 0:
      available.append(i)

  newTile = random.choice(available)

  if random.randint(1, 10) == 1:
    board[newTile] = 4
  else:
    board[newTile] = 2

def moveUp():
  changed = False

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * j + k] == 0 and board[4 * (j + 1) + k] != 0:
          board[4 * j + k] = board[4 * (j + 1) + k]
          board[4 * (j + 1) + k] = 0
          changed = True

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * j + k] == board[4 * (j + 1) + k] and board[4 * j + k] != 0:
        board[4 * j + k] = board[4 * j + k] * 2
        board[4 * (j + 1) + k] = 0
        changed = True

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * j + k] == 0 and board[4 * (j + 1) + k] != 0:
          board[4 * j + k] = board[4 * (j + 1) + k]
          board[4 * (j + 1) + k] = 0
          changed = True

  return changed

def moveDown():
  changed = False

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * (3 - j) + k] == 0 and board[4 * (2 - j) + k] != 0:
          board[4 * (3 - j) + k] = board[4 * (2 - j) + k]
          board[4 * (2 - j) + k] = 0
          changed = True

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * (3 - j) + k] == board[4 * (2 - j) + k] and board[4 * (3 - j) + k] != 0:
        board[4 * (3 - j) + k] = board[4 * (3 - j) + k] * 2
        board[4 * (2 - j) + k] = 0
        changed = True

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * (3 - j) + k] == 0 and board[4 * (2 - j) + k] != 0:
          board[4 * (3 - j) + k] = board[4 * (2 - j) + k]
          board[4 * (2 - j) + k] = 0
          changed = True

  return changed

def moveLeft():
  changed = False

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + j] == 0 and board[4 * k + j + 1] != 0:
          board[4 * k + j] = board[4 * k + j + 1]
          board[4 * k + j + 1] = 0
          changed = True

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * k + j] == board[4 * k + j + 1] and board[4 * k + j] != 0:
        board[4 * k + j] = board[4 * k + j] * 2
        board[4 * k + j + 1] = 0
        changed = True

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + j] == 0 and board[4 * k + j + 1] != 0:
          board[4 * k + j] = board[4 * k + j + 1]
          board[4 * k + j + 1] = 0
          changed = True

  return changed

def moveRight():
  changed = False

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + (3 - j)] == 0 and board[4 * k + (2 - j)] != 0:
          board[4 * k + (3 - j)] = board[4 * k + (2 - j)]
          board[4 * k + (2 - j)] = 0
          changed = True

  # Merge
  for j in range(3):
    for k in range(4):
      if board[4 * k + (3 - j)] == board[4 * k + (2 - j)] and board[4 * k + (3 - j)] != 0:
        board[4 * k + (3 - j)] = board[4 * k + (3 - j)] * 2
        board[4 * k + (2 - j)] = 0
        changed = True

  # Move
  for i in range(3):
    for j in range(3):
      for k in range(4):
        if board[4 * k + (3 - j)] == 0 and board[4 * k + (2 - j)] != 0:
          board[4 * k + (3 - j)] = board[4 * k + (2 - j)]
          board[4 * k + (2 - j)] = 0
          changed = True

  return changed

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

# This puts the two starting tiles
spawnTile()
spawnTile()

while True:
  printBoard()

  direction = input("Which direction do you want to go (up, down, left, right)? ").lower()
  while direction not in ["up", "down", "left", "right"]:
    print("Bad input!")
    direction = input("Which direction do you want to go (up, down, left, right)? ").lower()

  if direction == "up":
    if moveUp():
      spawnTile()
  elif direction == "down":
    if moveDown():
      spawnTile()
  elif direction == "left":
    if moveLeft():
      spawnTile()
  elif direction == "right":
    if moveRight():
      spawnTile()
```
