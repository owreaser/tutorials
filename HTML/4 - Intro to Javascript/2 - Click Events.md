## Click Events
Say you want to have something happen when you click on some text, but without using a link to trigger it. You can use the `.addEventListener` property for that!

To use it, you first need to get the element (`document.getElementById`). Then, just like innerText and innerHTML, you add `.addEventListener()` to it. Inside of the event listener, you need to specify what event you are looking for. For a click, it is just `click`.

So far, the code should look like this:
```js
document.getElementById(elementID).addEventListener("click");
```
Next, we are going to add `function() {}` inside the parenthesis, after the `click`, with a comma separating the values.
```js
document.getElementById(elementID).addEventListener("click", function() {});
```
Now, any code inside of the curly brackets will be ran when that element is clicked.

The `function() {}` basically tells the program, "Hey! This is a block of code! Run it!" Without it, it won't know what to do, as you can't just put code inside of the statement. If I wanted to console log something, I wouldn't just put `.addEventListener("click", console.log("click"))` because it will run the console.log and check if the output is some code that can be ran. The functions handle that for us.

```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      div {
        background-color: black;
        color: white;
        font-size: 24px;
        user-select: none;
      }
    </style>
  </head>

  <body>
    <div id="button">
      Click me!<br>
      I have been clicked 0 times!
    </div>
    <script>
      let counter = 0;
      document.getElementById("button").addEventListener("click", function() {
        counter = counter + 1;
        document.getElementById("button").innerHTML = "Click me!<br> I have been clicked " + counter + " times!";
      });
    </script>
  </body>
</html>
```
So thats cool and all, but now lets make it an actual button! Luckily, there is a built in `button` tag. It functions basically the same as any other element but looks like a button and has a slight color change when it is clicked.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
    </style>
  </head>

  <body>
    <button id="button">Click me!</button>
    <div id="output">The button has been clicked 0 times!</div>
    <script>
      let counter = 0;
      document.getElementById("button").addEventListener("click", function() {
        counter = counter + 1;
        document.getElementById("output").innerHTML = "The button has been clicked " + counter + " times!";
      });
    </script>
  </body>
</html>
```
