## Margins and Padding
Say you have two paragraphs but they are just too close to each other. How would you split them apart?
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .paragraph1 {
        color: maroon;
        background-color: salmon;
      }
      .paragraph2 {
        color: purple;
        background-color: plum;
      }
      .blackBackground {
        background-color: black;
      }
    </style>
  </head>

  <body class="blackBackground">
    <p class="paragraph1">I'm too close to my neighbor! They are way too loud!</p>
    <p class="paragraph2">You can't be talking! You are way louder than me!</p>
  </body>
</html>
```
To do that, we can use the `margin` and `padding` properties!

Before we get into those, however, we are first going to learn distance values in CSS.
### Distances
Here is a list of distance values for CSS:
* px - Pixels. 1px is one pixel.
* em - Font size of the parent element. 1em is 1 * font size.
* rem - Font size of the body element. 1rem is 1 * font size.
* vh - Height of the view area. 1vh is 1% of the view height.
* vw - Width of the view area. 1vw is 1% of the view width.
* % - The percentage of the direction relative to the parent element.

### Margin
The margins are, as the name suggests, margins. They apply to the top, bottom, left, and right sides of an element.

Margins don't apply any styles of the element it is applied to, it takes them from the parent element.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .paragraph1 {
        color: maroon;
        background-color: salmon;
        margin: 32px;
      }
      .paragraph2 {
        color: purple;
        background-color: plum;
        margin: 32px;
      }
      .blackBackground {
        background-color: black;
      }
    </style>
  </head>

  <body class="blackBackground">
    <p class="paragraph1">This is better, but now I feel squished!</p>
    <p class="paragraph2">Yeah, extend use sideways please!</p>
  </body>
</html>
```
As you can see, this applies to all sides, including the left and right. Say we just want it to go on the bottom. We can achieve this by making the `margin-bottom` and `margin-top` properties have the size we want it to and then have the `margin` property, which also applies the value to `margin-left` and `margin-right`, blank.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .paragraph1 {
        color: maroon;
        background-color: salmon;
        margin-top: 32px;
        margin-bottom: 32px;
      }
      .paragraph2 {
        color: purple;
        background-color: plum;
        margin-top: 32px;
        margin-bottom: 32px;
      }
      .blackBackground {
        background-color: black;
      }
    </style>
  </head>

  <body class="blackBackground">
    <p class="paragraph1">This is better, but now I want my color to extend further!</p>
    <p class="paragraph2">I agree with you for once!</p>
  </body>
</html>
```
### Padding
Padding works just like margins, however instead of inheriting styles from the parent element, it keeps them from the one it is applied to.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .paragraph1 {
        color: maroon;
        background-color: salmon;
        padding-top: 32px;
        padding-bottom: 32px;
      }
      .paragraph2 {
        color: purple;
        background-color: plum;
        padding-top: 32px;
        padding-bottom: 32px;
      }
      .blackBackground {
        background-color: black;
      }
    </style>
  </head>

  <body class="blackBackground">
    <p class="paragraph1">Perfect! Thank you!</p>
    <p class="paragraph2">Yeah!</p>
  </body>
</html>
```
