## Coloring Text
### Text color
Lets define a class where the text color is red. To color text, you can use the `color` property:
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .red {
        color: red;
      }
    </style>
  </head>

  <body>
    <p class="red">Hello world!</p>
  </body>
</html>
```
To view a list of colors that CSS supports, you can go <u>[here](https://www.w3schools.com/cssref/css_colors.php)</u>. The CSS name, Hex, and RGB properties are the only ones useful for CSS.

There are also other ways to use colors in CSS.

You can also set it to a hex color like this:
```css
.red {
  color: #ff0000
}
```
Note that you can also use shorthand hex, like `#f00`, which would produce the same output as before. However, you can not do two character shorthand hex, such as `#ff`, which some programs would recognize as white, however not CSS.

If you want to use RGB, you can do this:
```css
.red {
  color: rgb(255, 0, 0)
}
```
After every property in CSS, there has to be a semicolon (`;`). This doesn't count for the last item inside the class, however it is still good practice to use it anyways. The semicolon is for the program to know when to start a new property and end the old one. Just like HTML, CSS can be written on one line.
### Background color
To change the background color with CSS, it is pretty much the same as changing the normal color. However, instead of the `color` property, you use the `background-color` property.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .red {
        color: white;
        background-color: red;
      }
    </style>
  </head>

  <body>
    <p class="red">Hello world!</p>
  </body>
</html>
```
