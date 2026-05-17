## Paragraphs
Paragraphs are... well... paragraphs.

They are defined using the `<p>` tag.

Just like headings, paragraphs take up their own line. That means that the output of this:
```html
<p>Hello</p> <p>World!</p>
```
would be...
```
Hello
World!
```
### Other "Paragraphs"
There are other ways to display text. The first is using a `<div>` tag.

It functions exactly the same as the `<p>` tag, however it is more so meant to be a container for other elements.

Another way is using the `<span>` tag. This functions like the `<p>` tag, however it is inline, so if you have multiple, it won't make a newline. That means that
```html
<span>Hello</span> <span>World!</span>
```
would output
```
Hello World!
```
There is no advantage for doing this now, however when we get into CSS, it will become more useful as you can style only part of a paragraph.

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <p>Hello</p> <p>World!</p>
    <div>Hello</div> <div>World!</div>
    <span>Hello</span> <span>World!</span>
  </body>
</html>
```
