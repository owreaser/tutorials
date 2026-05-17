### Detecting a Loss
Right now, if the player can't move anywhere, nothing happens. To fix this, we just need to detect if someone loses.

To do this, we can loop through the list, and check if two adjacent tiles on the board are equal. If they are, then the game isn't over.

To check horizontally, we can use a function like this:
```python3
def checkForLoss():
  for i in range(3):
    for j in range(4):
    if board[i + j * 4] == board[i + 1 + j * 4]:
      return False
```
And for vertically, we can just swap `i` and `j` and make sure that it is +4 instead of +1:
```python3
if board[j + i * 4] == board[j + 4 + i * 4]
```
There is one more issue. Sometimes, there can be no two adjacent tiles that are equal, however there are still moves because there is an empty space. To fix this, we can loop through the board list and check if any of them are 0. Or, we can just use `in` to check if 0 is inside the board. The final loss detection function will look something like this:
```python3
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
```
To check for a loss, we can just call this function at the end of the while loop.
