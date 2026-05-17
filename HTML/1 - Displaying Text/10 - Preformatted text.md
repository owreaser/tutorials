## Preformatted text
Say you have some code that you want to display. How about a simple python program that displays `"Hello world!"` 10 times. You make the html, and...
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    for i in range(10): <br>
        print("Hello world!")
  </body>
</html>
```
That is pretty underwhelming. Because HTML trims the extra spaces, it doesn't really make sense as python code. We can fix this by using the `<pre>` tag. Anything in this will not have any newlines or whitespace removed.

Let's reformat the previous code to use the pre tag.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <pre>
for i in range(10):
    print("Hello world!")
    </pre>
  </body>
</html>
```
Perfect! It also makes it into a monospace font, or a font where all characters have an equal width!

Notice that we had to unindent the code? If we didn't, there would have been a lot of extra space before of the code as a result of the indentation.
