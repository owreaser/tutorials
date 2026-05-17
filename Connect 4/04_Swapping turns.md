### Swapping turns
The next thing we need to do is a very simple thing. We need to swap turns every move. To do this, we can just inject some code into the part that sets the board to a new tile.

The code we can use for this can look something like this:
```python3
if turn == 1:
  turn = 2
else:
  turn = 1
```
Now, we can just put that into the program in the right spot and it will just work.
