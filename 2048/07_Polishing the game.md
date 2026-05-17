### Polishing the Game
Right now, the game works, but there are still a few things that can be improved.

First, we can also allow the user to use w, a, s, and d to input the directions. This will make the main while loop look something like this:
```python3
while True:
  printBoard()

  direction = input("Which direction do you want to go (up, down, left, right)? ").lower()
  while direction not in ["up", "down", "left", "right", "w", "a", "s", "d"]:
    print("Bad input!")
    direction = input("Which direction do you want to go (up, down, left, right)? ").lower()

  if direction in ["up", "w"]:
    if moveUp():
      spawnTile()
  elif direction in ["down", "s"]:
    if moveDown():
      spawnTile()
  elif direction in ["left", "a"]:
    if moveLeft():
      spawnTile()
  elif direction in ["right", "d"]:
    if moveRight():
      spawnTile()

  checkForLoss()
```
The next thing is that when the player loses, nothing happens. To fix this, we can change `checkForLoss()` to `if checkForLoss()`, and then add things in the if statement to do when the game is over.
```python3
if checkForLoss():
  printBoard()
  print("You lost!")
  break
```
The `break` keyword exits the while loop, so it doesn't keep looping forever.

The final 2048 game is below!
```python3
import random

board = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

def checkForLoss():
  for i in range(3):
    for j in range(4):
      if board[i + j * 4] == board[i + 1 + j * 4]:
        return False

      if board[j + i * 4] == board[j + 4 + i * 4]:
        return False

  if 0 in board:
    return False

  return True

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
  while direction not in ["up", "down", "left", "right", "w", "a", "s", "d"]:
    print("Bad input!")
    direction = input("Which direction do you want to go (up, down, left, right)? ").lower()

  if direction in ["up", "w"]:
    if moveUp():
      spawnTile()
  elif direction in ["down", "s"]:
    if moveDown():
      spawnTile()
  elif direction in ["left", "a"]:
    if moveLeft():
      spawnTile()
  elif direction in ["right", "d"]:
    if moveRight():
      spawnTile()

  if checkForLoss():
    printBoard()
    print("You lost!")
    break
```
