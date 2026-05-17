## Changing Sizes
To change the font size of a css element, you can use the `font-size` property. This can accept any of the units listed earlier, which means you can have a font size that adjusts accordingly depending on the displays width.
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .small {
        font-size: 12px;
      }
      .big {
        font-size: 32px;
      }
    </style>
  </head>

  <body>
    <p class="small">small text</p>
    <p class="big">BIG TEXT</p>
  </body>
</html>
```
### Calculating
Well, thats pretty cool. However, if you want to calculate something, then you have to use the `calc()` function.

Lets say we have a bunch of nested elements and we want each of them to have a larger padding than the previous one. We can do something like this:
```html
<!DOCTYPE html>

<html>
  <head>
    <style>
      .fontIncrease {
        font-size: calc(1em + 4px);
      }
      .base {
        font-size: 4px;
      }
    </style>
  </head>

  <body>
    <div class="base">
      0
      <div class="fontIncrease">
        1
        <div class="fontIncrease">
          2
          <div class="fontIncrease">
            3
            <div class="fontIncrease">
              4
              <div class="fontIncrease">
                5
                <div class="fontIncrease">
                  6
                </div>
                5
              </div>
              4
            </div>
            3
          </div>
          2
        </div>
        1
      </div>
      0
    </div>
  </body>
</html>
```
