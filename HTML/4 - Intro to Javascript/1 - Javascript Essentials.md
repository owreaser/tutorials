## Javascript Essentials
Javascript is the "programming language" for HTML. It allows you to do calculations, automate tasks, detect button presses, and much much more.

The most important thing to know is that javascript is written inside of a `<script>` tag, similar to how `<style>` works.
### Variables
One of the most important things in programming is variables. Variables store bits of information. To create a variable in Javascript, you can either use `let` or `var` to define it, and then `=` to set the value. Note that you can only use `let` or `var` once per variable, or else it will spit out an error. If you want to change a value, then y ou can just do `variable = value`.
```js
let one = 1
var two = "2"
```
Also, at the end of all lines, you should put a semicolon (`;`). This declares the end of the line, which is needed as just like everything else, Javascript can be condensed onto one line.
```js
let one = 1;
var two = "2";
```
Also, you can use a comma to continue variable definitions, so you don't have to write `let` or `var` every time.
```js
let one = 1, two = "2";
```
Also, as javascript declares newlines with a semicolon, you can separate them onto different lines, which makes it easier to read when you are defining large amounts of variables.
```js
let one = 1,
two = "2";

let three = 3,
    four = "4";
```
### Comments
To make a comment in Javascript, you can do the same thing that is done with CSS. Along with that, you can also do single line comments, which just go to the end of the current line.
```js
/*
  This comment can span multiple lines.
*/

// This one only does a single line

let one = 1, // Sets the one variable
    two = "2"; // Sets the two variable
```
### Console Logging
You can use `console.log()` to print out values to the console. To access the console, you can do `Ctrl/Command + Shift + I`, or press the `F12` key, or often you can right click on the page and click the "Inspect" button. Sometimes, the console is disabled, which is controlled by the administration in charge of your device, which can't be easily bypassed.

Next, with the inspect element open, you click on the `Console` tab.

From there, you can run any Javascript you want. Also, if you run code that has a `console.log` in it, it will print whatever it has inside of it to the console. This is good for debugging errors you get when running Javascript.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <script>
      console.log("Hello there!")
    </script>
  </body>
</html>
```
#### Beware of the Console!
Always be careful when being told to put code into the console, as it can be used to hack accounts and can send scammers your login info. Make sure you know what the code is doing before putting anything in the console
#### Errors
When Javascript has an error in it, it will print out the error into the console. This is important to remember as unlike other programs that tell you the error directly, the page will look completely normal to people unless they open the console to see the error.

### innerHTML
Say you want to set the value of an element to a random number. You can do this by first getting the element. Say we have an element with the id of `number`. We can get that with Javascript by doing this:
```js
document.getElementById("number");
```
To then set the value of it, we can use `.innerHTML`:
```js
document.getElementById("number").innerHTML = "something";
```
If we want to get a random number, we can use `Math.random`. This outputs a number that is more than or equal to 0 and less than 1, for example 0.96462221.

If we wanted to set the value of the element to that number, we can just set `innerHTML` to `Math.random()`.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <div id="number"></div>
    <script>
      document.getElementById("number").innerHTML = Math.random();
    </script>
  </body>
</html>
```
However, say you want to demonstrate how to create a code block and want to set the text of an element to say `<code>{{ Math.random() }}</code>` where the `{{ Math.random() }}` is the output of a math.random.

If we try that here, it thinks that we want it to become a code block, and uses the default code font.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <div id="number"></div>
    <script>
      document.getElementById("number").innerHTML = "<code>" + Math.random() + "</code>";
    </script>
  </body>
</html>
```
To bypass that, we can just use `innerText`. This functions the same as `innerHTML` however it escapes all characters that need to be escaped.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <div id="number"></div>
    <script>
      document.getElementById("number").innerText = "<code>" + Math.random() + "</code>";
    </script>
  </body>
</html>
```
Nice!

Another quick thing is that you can also use `innerText` or `innerHTML` to get the value of the element, instead of just setting it. For example:
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <div id="input">Whatever is here will go into the other div!</div>
    <div>Look at the output below!</div>
    <div id="output"></div>
    <script>
      document.getElementById("output").innerHTML = document.getElementById("input").innerHTML;
    </script>
  </body>
</html>
```
### If Statements
To make an if statement in Javascript, you do `if (condition) {code}`.

For example, if I wanted to check if a random number is less than 0.5, then I can do this:
```js
if (Math.random < 0.5) {
  document.getElementById("output").innerText = "The random number was less than 0.5!";
}
```
Note that you do NOT have to put semicolons after a curly bracket end.

Now, lets say you want to add an else statement to this. That is as simple as adding `else` after the curly bracket end.
```js
if (Math.random < 0.5) {
  document.getElementById("output").innerText = "The random number was less than 0.5!";
} else {
  document.getElementById("output").innerText = "The random number was more than 0.5!";
}
```
Now, what about else ifs? Sure, you can do this:
```js
if (condition) {code}
else {
  if (condition) {code}
  else {
    ...
  }
}
```
But that isn't very elegant. You can also do this:
```js
if (condition) {code}
else if (condition) {code}
else if (condition) {code}
else {code}
```
That is much easier, and doesn't require a bunch of curly bracket endings at the end of it!
### Loops
#### While Loops
While loops are loops that repeat until a certain condition is met. For example, if you wanted to loop through a piece of code until a random number is less than 0.1, then you can easily do that with a while loop.

The format for a while loop is similar to an if statement.
```js
while (condition) {code}
```
So if you wanted to count how many tries it took to get a random number below 0.1, then you can do something like this:
```js
let count = 1;
while (Math.random < 0.1) {
  count = count + 1;
}
document.getElementById("output").innerText = "It took " + count + " tries to get a random number below 0.1!";
```
#### For Loops
For loops are like while loops, however they can run code on each loop.

The format is as follows:
```js
for (starting_code; condition; code_on_loop) {
  code
}
```
It is usually used to loop over an array. Arrays are defined with square brackets (`[` and `]`), and are a list of values separated by a comma.
```js
let list = ["1", 2, "3"];
```
You can use for loops to loop through an array like this:
```js
for (let i = 0; i < list.length; i = i + 1) {
  console.log(list[i]); // Pretend this is doing something important
}
```
