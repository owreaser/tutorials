## Input Boxes
Say you wanted to get a users input. How do you do that? Well, you can use the `input` tag.

The input tag supports a variety of inputs, the default being text. You can change the type using the `type` attribute

You can use the `placeholder` attribute to show a "hint" to what the box should be, as seen above. This does not affect the value in any way.

Along with that, you can set the `value` attribute to change the value of the input. To get the value of an input, you can also use the value attribute. Just like innerText/innerHTML, you can use this to set and get the value.

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input placeholder="This is an input!"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Below is a list of all input boxes, their `.value`, and an example.
* **checkbox**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="checkbox"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
A checkbox that can be enabled or disabled.

Value: Always `'on'`. To get whether or not it is checked, use the `checked` property. (`...ById(...).checked`)
* **color**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="color"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Allows you to select a color.

Value: The color in hex format (Ex: `#56fd0e`)
* **date**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="date"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Allows you to select a date. Date format is automatic based on selected language.

Value: Returns the date as a string in the format `yyyy-mm-dd`, Ex. `2022-02-01` would be February 1st, 2022.
* **datetime-local**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="datetime-local"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Functions the same as `date` however allows you to input time as well.

Value: Returns the date and time as a string in the format `yyyy-mm-ddThh-MM` where the `T` is the letter t. Ex. `2022-02-01T03:45` would be February 1st, 2022 at 03:45 (AM)
* **email**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="email"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Functions like a normal text box. Most browsers allow email autofilling.

Value: Returns the value of the input box.
* **file**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="file"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Allows user to select a file from their local files. You can use the `multiple` attribute to allow uploading more than one file.

Value: Returns `C:\fakepath\{{ filename }}` where `{{ filename }}` is the name of the file.
* **month**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="month"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Allows inputting of a month and a year.

Value: Returns a date in the format of `yyyy-mm`.
* **number**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="number"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Functions like a normal input but every character has to be a number

Value: Returns the value of the input box.
* **password**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="password"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
Functions like a text box, however characters are replaced with bullet points to censor it.

Value: Returns the value of the input box.
* **range**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="range"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
A slider.

Value: A number between 0 and 100 (inclusive) depending on where on the slider the sliding thing is.
* **search**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="search"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
A normal text input with an `x` to clear the typed info

Value: Returns the value of the input box.
* **time**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="time"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
    </body>
</html>
```
Allows inputting of the time.

Returns the inputted time in the format `hh:mm`
* **text**

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <input type="text"><br>
    <button id="click">See .value</button>
    <div id="value"></div>
    <script>document.getElementById("click").addEventListener("click", function() {document.getElementById("value").innerText = document.getElementsByTagName("input")[0].value;});</script>
  </body>
</html>
```
The type of the input.

Value: Returns the value of the input box.
