## Headings
The first HTML tag we are going to look at are the heading tags.

There are 6 headings, each with a different default text size, however this can all be manually changed.

Heading tags are defined by an `h` and then the number corresponding. 1 is the largest and 6 is the smallest.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <h1>Headings</h1>
    <h2>Are</h2>
    <h3>Pretty</h3>
    <h4>Useful</h4>
    <h5>As</h5>
    <h6>Headings</h6>
  </body>
</html>
```

Headings are greedy and take a line to themselves, so if you were to do something like this:
```html
<h3>Hello</h3> World!
```
The output would be like this:
<pre>
<h3>Hello</h3>World!
</pre>
