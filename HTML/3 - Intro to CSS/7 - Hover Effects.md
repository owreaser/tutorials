## Hover Effects
Say you have a block of text and you want to change the background color when it is being hovered over. You can do that with the class property `hover`!

To use it, you take the class, say `red`, and append `:hover` to the end of it.
```css
.red:hover {
  /* do stuff here */
}
```
Any properties inside there will be applied to any element with the class `red` that is being hovered over by the cursor. When the cursor un-hovers the element, the properties will no longer be applied and it will go back to normal.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .red {
        color: white;
        background-color: red;
        font-size: 32px;
        margin: 0px;
        padding: 12px;
      }
      .red:hover {
        color: green;
        background-color: pink;
        font-size: 64px;
      }
    </style>
  </head>

  <body>
    <p class="red">Hover over me!</p>
  </body>
</html>
```
Also, inside the original class definition, you can add a `transition` property, which will make the hover smoothly transition over a period of time.

The units for the transition can be `s` (seconds), or `ms` (milliseconds, 1/1000 of a second)
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .red {
        color: white;
        background-color: red;
        font-size: 32px;
        margin: 0px;
        padding: 12px;
        transition: 1.5s;
      }
      .red:hover {
        color: green;
        background-color: pink;
        font-size: 64px;
      }
    </style>
  </head>

  <body>
    <p class="red">Hover over me!</p>
  </body>
</html>
```
