## Fonts
Lets say you don't like the default font and want to change it to, say, Arial (the default font for Google Docs). You can easily do that with the css `font-family` property!
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .arial {
        font-family: Arial;
      }
    </style>
  </head>

  <body>
    This font is different from <span class="arial">this font</span>!
  </body>
</html>
```
Here are a list of the fonts that are built into CSS, in alphabetical order:
* <span style="font-family: 'Arial'">Arial</span>
* <span style="font-family: 'Brush Script MT'">Brush Script MT</span>
* <span style="font-family: 'Courier New'">Courier New</span>
* <span style="font-family: 'Garamond'">Garamond</span>
* <span style="font-family: 'Georgia'">Georgia</span>
* <span style="font-family: 'Tahoma'">Tahoma</span>
* <span style="font-family: 'Times New Roman'">Times New Roman</span>
* <span style="font-family: 'Trebuchet MS'">Trebuchet MS</span>
* <span style="font-family: 'Verdana'">Verdana</span>

If these are not enough for you, you can also look for external fonts on sites like [Google Fonts](https://fonts.google.com/).

To get a font from Google Fonts, go to a font you like.

From there, scroll down and click on the weight that you want. Next, you click on the button that says `@import`. Next, you click the copy button on the first textbox. You can then paste that into the head section of html. To use the font, you can set the `font-family` property to what is specified in the second textbox. Note that you likely won't need the quotation marks, but it doesnt hurt to have them anyways.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      @import url('https://fonts.googleapis.com/css2?family=Poppins&display=swap');

      .importFont {
        font-family: "Poppins";
      }
    </style>
  </head>

  <body class="importFont">
    Look, Mom! I imported a font!
  </body>
</html>
```
