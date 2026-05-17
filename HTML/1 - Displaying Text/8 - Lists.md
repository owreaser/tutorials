## Lists
There are two types of list in HTML. There are Ordered lists and
### Unordered Lists
An unordered list is a list that is by default marked with bullet points.

An unordered list can be made with a `<ul>` tag. Inside that tag are `<li>` tags, or list items. For example, an unordered list with 3 items would look like this:
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <ul>
      <li>Coffee</li>
      <li>Tea</li>
      <li>Milk</li>
    </ul>
  </body>
</html>
```
### Ordered Lists
An ordered list is a list that uses a number of some kind to show a list of things.

An ordered list can be made with a `<ol>` tag. Inside that tag are `<li>` tags, or list items. For example, an ordered list with 3 items would look like this:
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <ol>
      <li>Coffee</li>
      <li>Tea</li>
      <li>Milk</li>
    </ol>
  </body>
</html>
```
You can also use the `start` attribute to offset the list by a certain amount.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <ol start="10">
      <li>First!</li>
      <li>Second!</li>
      <li>Third!</li>
    </ol>
  </body>
</html>
```
Along with that, you can also use the `type` attribute to change the type of the list.

Valid options are:
* 1 - Numerical ordering
* A - Alphabetical ordering (uppercase)
* a - Alphabetical ordering (lowercase)
* I - Roman numerals (uppercase)
* i - Roman numerals (lowercase)

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <ol type="i">
      <li>Coffee</li>
      <li>Tea</li>
      <li>Milk</li>
      <li>Juice</li>
      <li>More milk</li>
      <li>Water</li>
      <li>Probably other things</li>
    </ol>
  </body>
</html>
```
### Other Info
You can also nest lists inside lists. This works for ordered lists and unordered lists, and they can even be mixed together.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <ol>
      <li>Coffee</li>
      <li>Tea
        <ol>
          <li>Black tea</li>
          <li>Green tea</li>
        </ol>
      </li>
      <li>Milk</li>
    </ol>
  </body>
</html>
```
