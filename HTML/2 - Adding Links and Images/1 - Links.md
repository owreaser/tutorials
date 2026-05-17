## Links
In order to add a link to your page, you can use the `<a>` tag.

Just putting an a tag will do nothing, even if there is a link inside of it. To make the a tag actually function as a link, it needs the `href` property.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <a href="https://example.com/">Example</a>
  </body>
</html>
```
As you may have noticed, the content *inside* the a tag can be whatever you want. That means you can have a link that **looks like** it will go to some website, however in reality, it goes to a **different** website.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <a href="https://google.com/">https://youtube.com/</a>
  </body>
</html>
```
There are also other properties that can manipulate how the link works.

The main one is `target`.

As you might have noticed, whenever you click the link, it redirects you to the website in the current tab.

The most important one is `"_blank"`, which opens the page in a new tab, however you can also use `"popup"` to open the webpage in a popup window. Note that a lot of browsers block popup windows, or treat it as `"_blank"`.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <a target="_blank" href="https://google.com/">https://youtube.com/</a>
  </body>
</html>
```
