### Moving the Tiles Down
The next thing to do it to make sure that the tiles move as far down as they can when the user inputs.

To start, we should make it accept a user input. We can make it ask for a number, 1-7, which corresponds to one of the seven columns. We can also print out the numbers on the columns to make it more clear.

To accept an input, we can use the input function:
```python3
input("Enter the column number for where you want to go: ")
```
Then, we can just set it to a variable to save it.

Now, we need to check if it is a 1-7. To do this, we can use the `in` operator. This checks whether or not a certain value is in a list or a string. For example, if I check if `"5" in ["4", "5", "6"]`, it would output `True` because `"5"` is in that list.

This also works for strings, so for example, we can check if `"lo wor" in "Hello world!`. This would return `True` because `"lo wor"` is in `"Hello world!"`.

The problem with strings is that it checks for any length. For exampl, if we checked if the input is a number 1-7 with strings, like this:
```python3
x = input("Enter the column number for where you want to go: ")

if x in "1234567":
  print(True)
else:
  print(False)
```
The program would return `True` if the user inputted, say "234", because that exact string is in the original string. To fix this, we will have to use a list with `in` instead of a string.
```python3
if x in ["1", "2", "3", "4", "5", "6", "7"]:
  print(True)
else:
  print(False)
```
This checks if the value of x is exactly the same as one or more of the list items.

Now that we got inputs, we need to make sure that we push the tile all the way down to the bottom of the board.

Now that we are sure that `x` is a number 1-7, we can use `int()` to convert it into an actual number. The reason we didn't do this earlier is that python spits out an error if something that can't be turned into a number, say `"cats"`, gets put into the `int()` function.

Since `x` is now a number, we can use it to index a list.

To get the correct index of the list, we need to do `row * 7` and then add `column`. However, because list indexing starts at 0, and the input starts at 1, we need to subtract one from column to get the correct index. So now, we just need to figure out the row.

To do this, we can use a for loop to loop through the column that the user inputted. Then, we can just take the lowest space that is a zero and use that index. We can do something like this:
```python3
row = -1 # Set the variable used to get the row
for i in range(6): # Loop 6 times for the 6 columns
  if board[(i * 7) + (x - 1)] == 0:
    row = i
```
This program will set the row variable to the lowest space that is a 0. If there are no spaces, then it will stay at -1.

Next, we just need to set that board position to 1 or 2, for X or O. But, we need to make sure that row isn't -1.
```python3
if row != -1:
  board[(row * 7) + (x - 1)] = turn
else:
  print("That column is full!")
```
The full code so far looks something like this:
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
    else:
      print("That column is full!")
  else:
    print("Invalid column number!")
```
