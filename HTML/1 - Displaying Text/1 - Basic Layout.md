## Basic Layout
There are some basic things in HTML that make the page work.

Before we start, here are some basic terms:
* **Tag**: The name of the thing that is surrounded by the greater than and less than symbols. For example, "body tag" would reference all `<body>`s and `</body>`s
* **Element**: A specific thing, not an entire group like tag. For example, if I had a document with two `<body>` tags, you would call an individual one an element.

Also, HTML does some automatic formatting for the text. For example, if you type two spaces, it only registers one. It also trims extra spaces on the start and end of the line and treats a newline as a single space that can also be trimmed.

### DOCTYPE
The first of which is the `<!DOCTYPE html>`. This tells the web browser "Hey! This is an HTML file! Make sure to display it like one!" This isn't strictly necessary, however without it it can cause display issues, and on some older browsers, won't display at all.

So far, it will look like this:
```html
<!DOCTYPE html>
```

### &lt;html&gt;
The next part of an HTML document is the `<html>` tag. This is the container for all the things in the webpage except the doctype.

Now, it should look like this:
```html
<!DOCTYPE html>

<html>
```
But wait! Theres more to the `<html>` tag. This is because we are starting the tag, however it is never being ended. Most newer browsers automatically insert the end to tags, however it is still good practice to do them yourself too.

To end a tag, you do the same thing as the tag start, however you put a slash before the tag name. So the end tag for `<html>` will be `</html>`. This applies for all tags that have the ability to hold contents.

So now, with the HTML end tag, the base document should look like this:
```html
<!DOCTYPE html>

<html>
</html>
```
Before we go any further, it is good to note that any newlines aren't needed, as HTML can be written on one line or one hundred lines, it depends on how you are using it. So, we can rewrite the current code like this:
```html
<!DOCTYPE html> <html></html>
```
It however is recommended to add newlines and indentation as it makes it easier to read the code.

### &lt;head&gt; and &lt;body&gt;
These two tags should go **INSIDE** the HTML tag. You can do this by putting them in between the start and end tags.

The next part of the document is the head. This is used to contain styles, titles, and other data for the document. This should never be used to contain any text or anything like that. It isn't very useful in the current stage of learning, however will become way more useful later on with CSS.

The `<body>` tag is the container for all of the text and images, or other things that are displayed to the user. It shouldn't go inside the head tag, as that is used to contain document metadata. To do this, we can put it after the head tag has been ended.

The current page should now look like this:
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    Hello world!
  </body>
</html>
```
You can put any text inside of the `<body>` tag, and it will display in your web browser.
