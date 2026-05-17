### Displaying the Board
The first thing we need to do is to display the board. To do that, we should first create the board.

Since the goal is to get to the 2048 tile, we should probably make there be at least 4 characters of space for the numbers to go.

There is an example board below, however feel free to make your own!
```
+----+----+----+----+
|    |    |    |    |
+----+----+----+----+
|    |    |    |    |
+----+----+----+----+
|    |    |    |    |
+----+----+----+----+
|    |    |    |    |
+----+----+----+----+
```
To print it out with the numbers, we would need to make some variables to store them. However, we can instead use a list, which is basically a variable that can store as many values as you want.
```python3
#        1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16
board = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```
As you can see, it is storing 16 values, which correspond to the 16 places where a tile can go in 2048 (4x4)

To implement it into the board, we will have to "index" the list, or get a certain value from it. To do that, we can do something like this:
```python3
board[2] # -> 0
```
Lists start at 0, so our board list would go from 0 to 15.

To plug this into the board, we can do something like this:
```python3
board = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

print("+----+----+----+----+")
print("|" + str(board[0]) + "|" + str(board[1]) + "|" + str(board[2]) + "|" + str(board[3]) + "|")
print("+----+----+----+----+")
print("|" + str(board[4]) + "|" + str(board[5]) + "|" + str(board[6]) + "|" + str(board[7]) + "|")
print("+----+----+----+----+")
print("|" + str(board[8]) + "|" + str(board[9]) + "|" + str(board[10]) + "|" + str(board[11]) + "|")
print("+----+----+----+----+")
print("|" + str(board[12]) + "|" + str(board[13]) + "|" + str(board[14]) + "|" + str(board[15]) + "|")
print("+----+----+----+----+")
```
We are using the `str()` because currently, the items in `board` are numbers, and you can't combine a number and text in python, so the `str()` converts the number to text.

There are two things about this that don't work.
1. The numbers no longer lines up, because we put four spaces, and "0" is only one digit long.
2. We don't want to see the 0s, because normally in 2048, they are replaced with blank spaces.

To fix the first one, we can add something else after the `str(board[X])`.

We need to get the amount of digits in the number, and then subtract that from 4, and then put that many spaces after the number. Luckily, this isn't super hard. We can do something like this:
```python3
" " * (4 - len(str(board[X])))
```
This looks quite complicated, however it really isn't. First, there is the space, in quotation marks. We are then multiplying it by four minus the length of the board index. Multiplying a string makes it repeat that amount of times. If we plug this into the previous print statements, it should look something like this:
```python3
board = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

print("+----+----+----+----+")
print("|" + str(board[0]) + " " * (4 - len(str(board[0]))) + "|" + str(board[1]) + " " * (4 - len(str(board[1]))) + "|" + str(board[2]) + " " * (4 - len(str(board[2]))) + "|" + str(board[3]) + " " * (4 - len(str(board[3]))) + "|")
print("+----+----+----+----+")
print("|" + str(board[4]) + " " * (4 - len(str(board[4]))) + "|" + str(board[5]) + " " * (4 - len(str(board[5]))) + "|" + str(board[6]) + " " * (4 - len(str(board[6]))) + "|" + str(board[7]) + " " * (4 - len(str(board[7]))) + "|")
print("+----+----+----+----+")
print("|" + str(board[8]) + " " * (4 - len(str(board[8]))) + "|" + str(board[9]) + " " * (4 - len(str(board[9]))) + "|" + str(board[10]) + " " * (4 - len(str(board[10]))) + "|" + str(board[11]) + " " * (4 - len(str(board[11]))) + "|")
print("+----+----+----+----+")
print("|" + str(board[12]) + " " * (4 - len(str(board[12]))) + "|" + str(board[13]) + " " * (4 - len(str(board[13]))) + "|" + str(board[14]) + " " * (4 - len(str(board[14]))) + "|" + str(board[15]) + " " * (4 - len(str(board[15]))) + "|")
print("+----+----+----+----+")
```
This works great, but these lines are getting pretty long. Here is an example of the code using a function to make the lines shorter:
```python3
def boardDisplay(number):
  return str(board[number]) + " " * (4 - len(str(board[number])))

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
As you can see, this is much more readable.

Now, to tackle the second problem. That being 0s being displayed when they should be blank tiles. Thankfully, this is a really easy fix.

In 2048, the only tile that ends with a `0` is the blank one. So, in the output, we can use `replace` to replace a zero followed by a space with two spaces.
```python3
def boardDisplay(number):
  return (str(board[number]) + " " * (4 - len(str(board[number])))).replace("0 ", "  ")
```
Notice how we wrapped the entire thing in parenthesis? This is because the `.replace` is "stickier" than the plus that is combining the number and spaces. This means that the `.replace` would only replace the `0 ` in the part that is just spaces, so it wouldn't do anything.

As you can see, this works, and the board is being correctly displayed.
```python3
board = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

def boardDisplay(number):
  return (str(board[number]) + " " * (4 - len(str(board[number])))).replace("0 ", "  ")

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
Feel free to mess with the values of `board`, you should see that it will correctly display the numbers and the correct amount of whitespace after it.
