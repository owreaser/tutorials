### Accepting a User Input
The next thing we should do is detect a user's input. Without this, then the game can never go anywhere.

We can start with a simple `input`:
```python3
input("Which direction do you want to go (up, down, left, right)? ")
```
The problem with this is that it accepts any value as an input.
To fix this, we can use a while loop to make sure the user inputs a valid input.
```python3
direction = input("Which direction do you want to go (up, down, left, right)? ")
while direction != "up" and direction != "down" and direction != "left" and direction != "right":
  print("Bad input!")
  direction = input("Which direction do you want to go (up, down, left, right)? ")
```
Here, the conditions in the while loop are quite long. We can fix this using the `in` operator. It checks if a value is in a list or string. We can use it to detect if `direction` is in a list that contains the valid moves.
```python3
while direction not in ["up", "down", "left", "right"]:
```
There is only one more issue with this. If the user capitalizes the input, it won't detect it, and prompt them to redo it. To fix this, we can force the input to be lowercase with `.lower()`.
```python3
direction = input("Which direction do you want to go (up, down, left, right)? ").lower()
while direction not in ["up", "down", "left", "right"]:
  print("Bad input!")
  direction = input("Which direction do you want to go (up, down, left, right)? ").lower()
```
As you can see, this works well!
