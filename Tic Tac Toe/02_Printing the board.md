### Printing the Board
The first thing we are going to do is printing the board. To do that, we would need to have 9 variables for each of the spaces where someone can play that can be used to determine which tile is where, and the actual board itself.

First, lets make the actual board. To do that, we can just use keys on the keyboard. Here is an example board, however feel free to make your own design.
```
 # I # I #
---+---+---
 # I # I #
---+---+---
 # I # I #
```
Don't forget to leave at least one character for the tiles! For the above board, they can go in the places marked with an pound symbol/hashtag (#), however that isn't going to be needed in the future, as it is going to be replaced with variables.

Now, let's make a simple python program to print out the board you chose. You don't need to add the markers here, however if it helps you, you can. Here is mine:
```python3
print("   I   I   ")
print("---+---+---")
print("   I   I   ")
print("---+---+---")
print("   I   I   ")
```
You can type your one here, and you can even click run to test it out:
```python3

```

There are a few other ways you can go about printing this. Feel free to try to adapt your board design to use these methods.

First, you can use triple quotes, which allow you to put a newline inside a quotation mark. You can see an example below:
```python3
print("""   I   I   
---+---+---
   I   I   
---+---+---
   I   I   """)
```
This seems like it would be nice, however when we add variables, it would get very annoying to do it that way as you would need to close and open the quotes at every variable.

Another option is to use the `\n` tag. This inserts a newline. The backslash "escapes" the n, which makes it turn into a newline. the downside to this is that it makes everything go onto only one line, which can make the code harder to read.
```python3
print("   I   I   \n---+---+---\n   I   I   \n---+---+---\n   I   I   ")
```

There are a few other things you can do with the backslash, for example in a quote, you can use backslash before another quote to prevent it from closing the string, like this:

```python3
# Output:
# This is a quotation mark printed ---> " <---
print("This is a quotation mark printed --> \" <--")
```
