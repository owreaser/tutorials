### Detecting a Win
The last thing we need to do is to check if there is a win, and make sure that there is a tie when the board fills up.

Lets start with the tie detection, because it will be easiest.

To do this, we can just check if there aren't any zeros left in the board.
```python3
if 0 not in board:
  print("Tie!")
else:
  print("Not tie!")
```
We just need to make sure we put this _after_ the win detection because if we put it before, someone _could_ win on the last tile, and if it is before, it would count it as a tie.

Now, for the win detection.

We can use for loops to lessen the amount of code we have to write.

Lets start with the horizontal win.
```
| 6                   |
| 5                   |
| 4                   |
| 3                   |
| 2                   |
| X  X  X  X  2  3  4 |
+---------------------+
```
It can move 6 upwards, and 4 across. To satisfy this, we can use two nested for loops.
```python3
for i in range(6): # Vertical
  for o in range(4): # Horizontal
    # Checks
```
Now, inside that, we need to check if the corresponding 4 tiles are equal to each other.

The corresponding positions are:
```python3
board[(i * 7) + o]
board[(i * 7) + (o + 1)]
board[(i * 7) + (o + 2)]
board[(i * 7) + (o + 3)]
```
Now, to add those to the for loops, it would look something like this:
```python3
for i in range(6):
  for o in range(4):
    if board[(i * 7) + o] == board[(i * 7) + (o + 1)] and board[(i * 7) + (o + 1)] == board[(i * 7) + (o + 2)] and board[(i * 7) + (o + 2)] == board[(i * 7) + (o + 3)]:
      print("Horizontal win!")
```
We can use backslashes to negate the newline, and make it so that it isn't one very long line. This is just for code aesthetic, as it doesn't affect the code in any way.
```python3
# Before:
if board[(i * 7) + o] == board[(i * 7) + (o + 1)] and board[(i * 7) + (o + 1)] == board[(i * 7) + (o + 2)] and board[(i * 7) + (o + 2)] == board[(i * 7) + (o + 3)]:

# After:
if board[(i * 7) + o]       == board[(i * 7) + (o + 1)] and \
   board[(i * 7) + (o + 1)] == board[(i * 7) + (o + 2)] and \
   board[(i * 7) + (o + 2)] == board[(i * 7) + (o + 3)]:
```
However, implementing this into the code gives us another issue. It counts four zeros, or blank spaces, in a row as a win. To fix this, we can just add another condition to the if statement that checks to make sure that the tiles aren't equal to zero.
```python3
for i in range(6):
  for o in range(4):
    if board[(i * 7) + o]       == board[(i * 7) + (o + 1)] and \
       board[(i * 7) + (o + 1)] == board[(i * 7) + (o + 2)] and \
       board[(i * 7) + (o + 2)] == board[(i * 7) + (o + 3)] and \
       board[(i * 7) + o]       != 0:
         print("Horizontal win!")
```
This can be any of the tiles, as it is checking if they are all equal, and if one isn't a zero. If they are all equal, and one is a zero, then they are all zeros.

Now that we got this one down, lets speed through the other ones.

For vertical wins:
```
| 3                   |
| 2                   |
| X                   |
| X                   |
| X                   |
| X  2  3  4  5  6  7 |
+---------------------+
```
3 up, 7 across.

Corresponding positions:
```python3
board[ (i * 7)      + o]
board[((i + 1) * 7) + o]
board[((i + 2) * 7) + o]
board[((i + 3) * 7) + o]
```
Checks:
```python3
for i in range(2):
  for o in range(7):
    if board[ (i * 7)      + o] == board[((i + 1) * 7) + o] and \
       board[((i + 1) * 7) + o] == board[((i + 2) * 7) + o] and \
       board[((i + 2) * 7) + o] == board[((i + 3) * 7) + o] and \
       board[ (i * 7)      + o] != 0:
         print("Vertical win!")
```
Diagonals:
```
|          3          |
|          2          |
| O        X  2  3  4 |
|    O  X             |
|    X  O             |
| X        O          |
+---------------------+
```
3 up, 4 across.

Corresponding positions:
```python3
# X:
board[ (i * 7)      + o]
board[((i + 1) * 7) + (o + 1)]
board[((i + 2) * 7) + (o + 2)]
board[((i + 3) * 7) + (o + 3)]

# O:
board[ (i * 7)      + (o + 3)]
board[((i + 1) * 7) + (o + 2)]
board[((i + 2) * 7) + (o + 1)]
board[((i + 3) * 7) + o]
```
Checks:
```python3
for i in range(3):
  for o in range(4):
    if board[ (i * 7)      + (o + 3)] == board[((i + 1) * 7) + (o + 2)] and \
       board[((i + 1) * 7) + (o + 2)] == board[((i + 2) * 7) + (o + 1)] and \
       board[((i + 2) * 7) + (o + 1)] == board[((i + 3) * 7) + o]       and \
       board[ (i * 7)      + (o + 3)] != 0:
         print("Diagonal win!")
    if board[ (i * 7)      + o]       == board[((i + 1) * 7) + (o + 1)] and \
       board[((i + 1) * 7) + (o + 1)] == board[((i + 2) * 7) + (o + 2)] and \
       board[((i + 2) * 7) + (o + 2)] == board[((i + 3) * 7) + (o + 3)] and \
       board[ (i * 7)      + o]       != 0:
         print("Diagonal win!")
```
Now, time for the final product!

```python3
turn = 1
win = False
board = [
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0
]

def connect4Tile(x):
  if board[x] == 1:
    return "X"
  elif board[x] == 2:
    return "O"
  return " "

while not win:
  print("| " + connect4Tile(0) + "  " + connect4Tile(1) + "  " + connect4Tile(2) + "  " + connect4Tile(3) + "  " + connect4Tile(4) + "  " + connect4Tile(5) + "  " + connect4Tile(6) + " |")
  print("| " + connect4Tile(7) + "  " + connect4Tile(8) + "  " + connect4Tile(9) + "  " + connect4Tile(10) + "  " + connect4Tile(11) + "  " + connect4Tile(12) + "  " + connect4Tile(13) + " |")
  print("| " + connect4Tile(14) + "  " + connect4Tile(15) + "  " + connect4Tile(16) + "  " + connect4Tile(17) + "  " + connect4Tile(18) + "  " + connect4Tile(19) + "  " + connect4Tile(20) + " |")
  print("| " + connect4Tile(21) + "  " + connect4Tile(22) + "  " + connect4Tile(23) + "  " + connect4Tile(24) + "  " + connect4Tile(25) + "  " + connect4Tile(26) + "  " + connect4Tile(27) + " |")
  print("| " + connect4Tile(28) + "  " + connect4Tile(29) + "  " + connect4Tile(30) + "  " + connect4Tile(31) + "  " + connect4Tile(32) + "  " + connect4Tile(33) + "  " + connect4Tile(34) + " |")
  print("| " + connect4Tile(35) + "  " + connect4Tile(36) + "  " + connect4Tile(37) + "  " + connect4Tile(38) + "  " + connect4Tile(39) + "  " + connect4Tile(40) + "  " + connect4Tile(41) + " |")
  print("+---------------------+")
  print("  1  2  3  4  5  6  7")

  x = input("Enter the column number for where you want to go: ")

  if x in ["1", "2", "3", "4", "5", "6", "7"]:
    x = int(x)

    row = -1
    for i in range(6):
      if board[(i * 7) + (x - 1)] == 0:
        row = i

    if row != -1:
      board[(row * 7) + (x - 1)] = turn
      if turn == 1:
        turn = 2
      else:
        turn = 1

      # Horizontal:
      for i in range(6):
        for o in range(4):
          if board[(i * 7) + o]       == board[(i * 7) + (o + 1)] and \
             board[(i * 7) + (o + 1)] == board[(i * 7) + (o + 2)] and \
             board[(i * 7) + (o + 2)] == board[(i * 7) + (o + 3)] and \
             board[(i * 7) + o]       != 0:
               if turn == 2:
                 print("X wins!")
               else:
                 print("O wins!")
               win = True

      # Vertical:
      for i in range(2):
        for o in range(7):
          if board[ (i * 7)      + o] == board[((i + 1) * 7) + o] and \
             board[((i + 1) * 7) + o] == board[((i + 2) * 7) + o] and \
             board[((i + 2) * 7) + o] == board[((i + 3) * 7) + o] and \
             board[ (i * 7)      + o] != 0:
               if turn == 2:
                 print("X wins!")
               else:
                 print("O wins!")
               win = True

      # Diagonal:
      for i in range(3):
        for o in range(4):
          if board[ (i * 7)      + (o + 3)] == board[((i + 1) * 7) + (o + 2)] and \
             board[((i + 1) * 7) + (o + 2)] == board[((i + 2) * 7) + (o + 1)] and \
             board[((i + 2) * 7) + (o + 1)] == board[((i + 3) * 7) + o]       and \
             board[ (i * 7)      + (o + 3)] != 0:
               if turn == 2:
                 print("X wins!")
               else:
                 print("O wins!")
               win = True
          if board[ (i * 7)      + o]       == board[((i + 1) * 7) + (o + 1)] and \
             board[((i + 1) * 7) + (o + 1)] == board[((i + 2) * 7) + (o + 2)] and \
             board[((i + 2) * 7) + (o + 2)] == board[((i + 3) * 7) + (o + 3)] and \
             board[ (i * 7)      + o]       != 0:
               if turn == 2:
                 print("X wins!")
               else:
                 print("O wins!")
               win = True

      if 0 not in board and not win:
        print("Tie!")
        win = True
    else:
      print("That column is full!")

  else:
    print("Invalid column number!")

print("| " + connect4Tile(0) + "  " + connect4Tile(1) + "  " + connect4Tile(2) + "  " + connect4Tile(3) + "  " + connect4Tile(4) + "  " + connect4Tile(5) + "  " + connect4Tile(6) + " |")
print("| " + connect4Tile(7) + "  " + connect4Tile(8) + "  " + connect4Tile(9) + "  " + connect4Tile(10) + "  " + connect4Tile(11) + "  " + connect4Tile(12) + "  " + connect4Tile(13) + " |")
print("| " + connect4Tile(14) + "  " + connect4Tile(15) + "  " + connect4Tile(16) + "  " + connect4Tile(17) + "  " + connect4Tile(18) + "  " + connect4Tile(19) + "  " + connect4Tile(20) + " |")
print("| " + connect4Tile(21) + "  " + connect4Tile(22) + "  " + connect4Tile(23) + "  " + connect4Tile(24) + "  " + connect4Tile(25) + "  " + connect4Tile(26) + "  " + connect4Tile(27) + " |")
print("| " + connect4Tile(28) + "  " + connect4Tile(29) + "  " + connect4Tile(30) + "  " + connect4Tile(31) + "  " + connect4Tile(32) + "  " + connect4Tile(33) + "  " + connect4Tile(34) + " |")
print("| " + connect4Tile(35) + "  " + connect4Tile(36) + "  " + connect4Tile(37) + "  " + connect4Tile(38) + "  " + connect4Tile(39) + "  " + connect4Tile(40) + "  " + connect4Tile(41) + " |")
print("+---------------------+")
```
