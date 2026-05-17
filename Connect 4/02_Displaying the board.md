### Displaying the Board
The first thing we need to do is to create a board to display in the first place. An example board is below, however feel free to make your own! Make sure that there is enough space for 7 tiles horizontally and 6 tiles vertically!
```
| #  #  #  #  #  #  # |
| #  #  #  #  #  #  # |
| #  #  #  #  #  #  # |
| #  #  #  #  #  #  # |
| #  #  #  #  #  #  # |
| #  #  #  #  #  #  # |
+---------------------+
```
Here is the example board, and it is going to be used throughout the rest of this tutorial. The `#` will be replaced with the variables used to store the tile positions. They are currently just placeholders so we know where they are going to be.

Now, lets make the variable to store where all the tiles are! We can use a list, which is basically a variable that holds as many values as you want, so it will be quite useful when there are 42 values that need to be stored.

We can define the list like this:
```python3
board = [
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0
]
```
This is separated onto separate lines so it is easier to see that it has enough values.

"Indexing" a list, or getting a value at a certain spot, starts counting at 0. So that means this list goes from `board[0]` to `board[41]`, storing 42 values.

We can add this to the board pretty easily, however there are some problems.

Lets say we want to display the first tile on the first row. We would first display `"| "`, and then add the board value for that position, so `board[0]`. However, if we just add them together as is, it will give an error. That is because `board[0]` is a number, and `"| "` is a "string," or text. To fix this, we can use the `str()` function. This converts anything to a string, so you can use it to combine two different types as a string. Displaying the first row would look something like this:
```python3
print("| " + str(board[0]) + "  " + str(board[1]) + "  " + str(board[2]) + "  " + str(board[3]) + "  " + str(board[4]) + "  " + str(board[5]) + "  " + str(board[6]) + " |")
```
The problem with this is that the line is *really* long. Also, in connect 4, we don't want to display numbers, like 0, 1, 2, etc. Instead, we want to display a blank space, player 1's tile, or player 2's tile. For this, we are going to use an "X" as player 1's tile and an "O" for player 2's tile. To make this at all doable, we can make a function that outputs an "X" if the position on the board is a 1 and an "O" if its a 2. We also want it to output a " " if its anything else. Also, if we do this, we won't need to make everything have a `str()` around it, just in the function.

To make a function, we can use `def functionName():`. Then, anything after that that is indented will be ran every time you "call," or "run" the function. To do that, you can do `functionName()`.

To input a value into a function, we can add a variable name inside the parenthesis in the line we are defining the function on. For example, if we wanted to input a value as the variable `x` into the function, we can define it like this: `def functionName(x):`, and run it like this: `functionName(10)`. This would run any code inside the function, and set the `x` variable to 10.

The `x` variable, however, is only inside the function. Lets say we had the following code:
```python3
def banana(number):
  x = number + 1

x = 0
banana(10)
print(x)
```
You would think that when you printed `x`, it would output an 11. However, because variables in functions are different than those outside, it doesn't change `x` and instead keeps the 0 value, and this prints 0.

Another property with functions is that to get a value out of them, you can use `return`. When the `return` keyword is called, it stops the function completely and outputs that value.

For example, lets say we had a function named `three`, and it had some code in it, that would print something, return three, and then print something else.
```python3
def three():
  print("something")
  return 3
  print("something else")
```
When you run this, it would print something, then return three. It would never print something else because returning a value completely stops the function.

If we want to get that value, we can just set a variable equal to the output of it, or even use it directly.

For example, if we had a function that took an input, `x`, and checked if it was equal to 1, and if it was, it would return "one". If it wasn't one, it would return "not one".
```python3
def isOne(x):
  if x == 1:
    return "one"
  else:
    return "not one"
```
Because a return completely stops the function, we don't actually need the else statement, as if it gets to there, it never be one in the first place, because if it was, it would have stopped the function already. That means we can do this:
```python3
def isOne(x):
  if x == 1:
    return "one"
  return "not one"
```
Now, lets say we want to use that value in a print statement. We can take the output and store it into a variable, and then use print with it.
```python3
mightBeOne = isOne(5)
print("5 is " + mightBeOne) # -> 5 is not one
```
We can go even further. Instead of defining a variable, we can use the output directly.
```python3
print("1 is " + isOne(1)) # -> 1 is one
```
Now, if we were to make a function that would output `"X"` if x is one, `"O"` if x is two, and then `" "` if x isn't one or two, we can do something like this:
```python3
def connect4Tile(x):
  if board[x] == 1:
    return "X"
  elif board[x] == 2:
    return "O"
  return " "
```
But wait! We can't access variables from inside a function! Or can we...

Well, in python, lists, classes, functions, and a few other objects are dumb and don't follow that rule. Since `board` is a list, it will always be accessible by the function. However, assuming board isn't a list, we can use `global`. This makes a variable accessible to a function. You can use it like this:
```python3
x = 10
def printX():
  global x
  print(x)

printX() # -> 10
```
Plugging the function we made into the board display for the first line, it would look something like this:
```python3
print("| " + connect4Tile(0) + "  " + connect4Tile(1) + "  " + connect4Tile(2) + "  " + connect4Tile(3) + "  " + connect4Tile(4) + "  " + connect4Tile(5) + "  " + connect4Tile(6) + " |")
```
It is still a really long line, but it now has more features for about the same line length. Also, it would be much shorter if we were to shorten the function name, but it doesn't really matter too much.

Here is the entire board printed out:
```python3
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

print("| " + connect4Tile(0) + "  " + connect4Tile(1) + "  " + connect4Tile(2) + "  " + connect4Tile(3) + "  " + connect4Tile(4) + "  " + connect4Tile(5) + "  " + connect4Tile(6) + " |")
print("| " + connect4Tile(7) + "  " + connect4Tile(8) + "  " + connect4Tile(9) + "  " + connect4Tile(10) + "  " + connect4Tile(11) + "  " + connect4Tile(12) + "  " + connect4Tile(13) + " |")
print("| " + connect4Tile(14) + "  " + connect4Tile(15) + "  " + connect4Tile(16) + "  " + connect4Tile(17) + "  " + connect4Tile(18) + "  " + connect4Tile(19) + "  " + connect4Tile(20) + " |")
print("| " + connect4Tile(21) + "  " + connect4Tile(22) + "  " + connect4Tile(23) + "  " + connect4Tile(24) + "  " + connect4Tile(25) + "  " + connect4Tile(26) + "  " + connect4Tile(27) + " |")
print("| " + connect4Tile(28) + "  " + connect4Tile(29) + "  " + connect4Tile(30) + "  " + connect4Tile(31) + "  " + connect4Tile(32) + "  " + connect4Tile(33) + "  " + connect4Tile(34) + " |")
print("| " + connect4Tile(35) + "  " + connect4Tile(36) + "  " + connect4Tile(37) + "  " + connect4Tile(38) + "  " + connect4Tile(39) + "  " + connect4Tile(40) + "  " + connect4Tile(41) + " |")
print("+---------------------+")
```
Feel free to test it by changing values in the `board` list to either one or two to check if it displays correctly!
