### Accepting a User Input
Now, we have to accept a user input. For this, we will need to put it in a loop so it happens more than once. We can do that with a `while True` loop. However, if we just put the prints in the loop, it will go forever. To prevent that, and to get a user input at the same time, we can use the `input` function.

For example, if you want to ask the user where they want to play, you could do something like this:
```python3
input("Where do you want to put your tile? ")
```
However, we want to make sure that the user inputs a valid input. In this case, I'm going to use 1-9, with their board positions corresponding to the position on the keypad/numpad.

To make sure the user inputs a 1-9, we can do something like this:
```python3
while True:
  position = input("Where do you want to put your tile? ")

  if position == "1" or position == "2" or position == "3" or position == "4" or position == "5" or position == "6" or position == "7" or position == "8" or position == "9":
    print("Valid input!")
  else:
    print("Invalid input!")
```
The problem with that is that there is one massive line that checks for each of the numbers separately. However, we can use the `in` condition to check if something is in a list or string. In this case, we are going to use a list, because if it was a string, it would count two adjacent numbers in the input as valid, and we don't want the user inputting "56" or something.

Here is an example use of `in`:

```python3
while True: # This just infinitely loops
  position = input("Where do you want to put your tile? ")

  # Checks if the position is valid
  if position in ["1", "2", "3", "4", "5", "6", "7", "8", "9"]:
    print("Valid input!")
  else:
    print("Invalid input!")

  print("   I   I   ")
  print("---+---+---")
  print("   I   I   ")
  print("---+---+---")
  print("   I   I   ")
```
