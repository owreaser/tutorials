### Checking for a Win
As you may have noticed, the current version of the game goes on forever. If someone gets three in a row, nothing happens. Lets change that.

First thing we need to do is figure out all possible winning combinations. I already wrote out all eight winning combinations below:
```
Board:
7 8 9
4 5 6
1 2 3

Possible wins:
  Horizontal:
    1, 2, and 3
    4, 5, and 6
    7, 8, and 9

  Vertical:
    1, 4, and 7
    2, 5, and 8
    3, 6, and 9

  Diagonal:
    1, 5, and 9
    3, 5, and 7
```
As you can see, it might be pretty easy to do a simple loop to do the horizontal and vertical ones, just adding a number each time, however the diagonal one will probably have to be hard-coded into the program. Remember, when you index the `board` list, it starts at zero, so we will have to subtract 1 from each of these numbers.

For the horizontal, we can do a loop like this:
```python3
# This loops three times, making the variable `i` be 0, 1, then 2
for i in range(3):
  # Horizontal:
  if board[i * 3] == board[i * 3 + 1] and board[i * 3 + 1] == board[i * 3 + 2]:
    print("Win!")
  # Vertical:
  if board[i] == board[i + 3] and board[i + 3] == board[i + 6]:
    print("Win!")
```
For the diagonal ones, we can just do something like this:
```python3
if board[0] == board[4] and board[4] == board[8]:
  print("Win!")
if board[2] == board[4] and board[4] == board[6]:
  print("Win!")
```
Implemented into the main program, it looks something like this:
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

  # Win checks
  for i in range(3):
    # Horizontal:
    if board[i * 3] == board[i * 3 + 1] and board[i * 3 + 1] == board[i * 3 + 2]:
      print("Win!")
    # Vertical:
    if board[i] == board[i + 3] and board[i + 3] == board[i + 6]:
      print("Win!")
  # Diagonal:
  if board[0] == board[4] and board[4] == board[8]:
    print("Win!")
  if board[2] == board[4] and board[4] == board[6]:
    print("Win!")
```
But, we need to do something if it wins. Right now, it prints `Win!`, however it keeps looping after that. To fix that, we can make the `while True` into a `while not win`, and make a variable called `win` with a default value of `False`. This will make it so that while `win` is `False`, it will continue looping.

Also, we can make the print statements say `print(turn + " wins!")` to make it show who wins when someone does. However, this will have to change the turn variable because it is reset before the win checks.

Also, to prevent us from having to type the print for the win four times, we can put it outside of the while loop, so when it stops looping, it will print it.
```python3
win = False
turn = "X"
board = [
  "1", "2", "3",
  "4", "5", "6",
  "7", "8", "9"
]

while not win:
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

  # Win checks
  for i in range(3):
    # Horizontal:
    if board[i * 3] == board[i * 3 + 1] and board[i * 3 + 1] == board[i * 3 + 2]:
      win = True
    # Vertical:
    if board[i] == board[i + 3] and board[i + 3] == board[i + 6]:
      win = True
  # Diagonal:
  if board[0] == board[4] and board[4] == board[8]:
    win = True
  if board[2] == board[4] and board[4] == board[6]:
    win = True

# Outside of the while loop
# Cycles the turn variable to actually know who won
if turn == "X":
  turn = "O"
else:
  turn = "X"

print(turn + " wins!")
```
Now, you may notice that if the game becomes a tie, it keeps looping, even though no one can play their tile anywhere. To fix this, we can loop through numbers 1-9 and check if that particular item in the board list is that corresponding number. If none of them are, that means the board is full. However, we have to put this after the win checks, because it is possible to win on a full board, but then it would say its a tie. That would look something like this:
```python3
board = [
  "1", "2", "3",
  "4", "5", "6",
  "7", "8", "9"
]

# Variable defaults to true.
fullBoard = True

# This goes from 0-8 because of course it does
for i in range(9):
  if board[i] == i + 1:
    fullBoard = False

if fullBoard:
  print("The board is full!")
else:
  print("The board is not full!")
```
If you run this, however, you can see that no matter what, the board is always apparently full. This is because the items in the board list are strings, which can be any text. However, the `i + 1` is an integer, or whole number. Python automatically says strings and integers aren't equal. To fix this, we can turn the `i + 1` into a string using the `str` function, just like how we used the `int` function.
```python3
board = [
  "1", "2", "3",
  "4", "5", "6",
  "7", "8", "9"
]

# Variable defaults to true.
fullBoard = True

# This goes from 0-8 because of course it does
for i in range(9):
  if board[i] == str(i + 1):
    fullBoard = False

if fullBoard:
  print("The board is full!")
else:
  print("The board is not full!")
```
Now, we can add this to the program. But, if we do and a game does end up being a tie, then it still says someone won. To fix this, we can change the `else` at the very end of the program to an `elif`, which is essentially a combination of an `else` and an `if`. If we do something like this:
```python3
if turn == "X":
  turn = "O"
elif turn == "O":
  turn = "X"

print(turn + " wins!")
```
It will only set turn to `X` if turn is already set to `O`. We can then change the turn variable to something in the check for if the board is full, and then set the `win` variable to true to end the for loop.

The final program should look something like this:
```python3
win = False
turn = "X"
board = [
  "1", "2", "3",
  "4", "5", "6",
  "7", "8", "9"
]

while not win:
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

  # Win checks
  for i in range(3):
    # Horizontal:
    if board[i * 3] == board[i * 3 + 1] and board[i * 3 + 1] == board[i * 3 + 2]:
      win = True
    # Vertical:
    if board[i] == board[i + 3] and board[i + 3] == board[i + 6]:
      win = True
  # Diagonal:
  if board[0] == board[4] and board[4] == board[8]:
    win = True
  if board[2] == board[4] and board[4] == board[6]:
    win = True

  # Checks if the board is full, AKA a tie
  fullBoard = True
  for i in range(9):
    if board[i] == str(i + 1):
      fullBoard = False

  if fullBoard:
    win = True
    turn = "No one"

# Outside of the while loop
# Cycles the turn variable to actually know who won
if turn == "X":
  turn = "O"
elif turn == "O":
  turn = "X"

print(turn + " wins!")
```
