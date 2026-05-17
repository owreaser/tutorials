## Table
A table in HTML is like a list with an extra layer for the columns.

A table is defined with the `<table>` tag. Inside there are `<tr>` tags, or table rows. There can be as many as needed, just like list items.

Next, there are `<td>` tags, for the table data. These are the columns of the table.

For example, here is a simple table:
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <table>
      <tr>
        <td>Animal</td>
        <td>Lifespan</td>
      </tr>
      <tr>
        <td>Cat</td>
        <td>13-17 years</td>
      </tr>
      <tr>
        <td>Dog</td>
        <td>10-15 years</td>
      </tr>
      <tr>
        <td>Rabbit</td>
        <td>8-12 years</td>
      </tr>
    </table>
  </body>
</html>
```
A special thing with tables, however, is the table header (`<th>`). This is treated as a label for the table, and can be used in the place of a `<td>` tag.

Here is the same table however with headings.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <table>
      <tr>
        <th>Animal</th>
        <th>Lifespan</th>
      </tr>
      <tr>
        <td>Cat</td>
        <td>13-17 years</td>
      </tr>
      <tr>
        <td>Dog</td>
        <td>10-15 years</td>
      </tr>
      <tr>
        <td>Rabbit</td>
        <td>8-12 years</td>
      </tr>
    </table>
  </body>
</html>
```
