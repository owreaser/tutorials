## Tag and ID styling
Along with classes, you can also style elements by the tag or an ID.

### IDs
IDs are unique for every element. That means that you can't have two elements with the same ID. IDs are like that so that it is easier to get a certain element with CSS or Javascript, which will be explained soon.

You can set an element's ID with the `id` attribute, like this:
```html
<div id="red">This div has an ID of 'red'!</div>
```
To reference an ID for a style, you can put a pound/hashtag (`#`) symbol before the ID. For example, to style an element with the ID `red`:
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      #red {
        color: red;
        background-color: black;
        font-size: 24px;
        font-family: Arial
      }
    </style>
  </head>

  <body>
    <div id="red">This div has an ID of 'red'!</div>
    <div>This div does not!</div>
  </body>
</html>
```
### Tags
There is yet another way to style elements. That is by styling all elements with a specific tag. To specify a tag, you don't need to put anything before or after it. For example:
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      div {
        background-color: orange;
        font-size: 24px;
      }
      body {
        font-family: Arial;
      }
    </style>
  </head>

  <body>
    <div>I'm a div!</div>
    <p>I'm a paragraph!</p>
    <div>I'm also a div!</div>
  </body>
</html>
```
