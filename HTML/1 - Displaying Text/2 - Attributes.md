## Attributes

Attributes are little bits of information given to an element. They can be set in the tag start, using the format `attrName="value"`, or just `attrName` depending on if the attribute needs a value.

A simple example of this is the `hidden` tag, which hides whatever element it is given to. Because it just hides it, it doesn't have a value that needs to be assigned. Let's assign the `hidden` attribute to the body tag!
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body hidden>
    Hello world!
  </body>
</html>
```
This gives the body element the attribute `hidden`. This means that the "Hello world!" will no longer be displayed. This can be assigned to any element, no matter if they can hold content or not.

It is often recommended to give the `<html>` tag the `lang` attribute to help the browser to figure out which language the page is in. For example...
```html
<!DOCTYPE html>

<html lang="en-US">
  ...
</html>
```
would tell the browser that the page is made with US english. The `lang` attribute uses the standardized **[IETF BCP 47 language tag](https://en.wikipedia.org/wiki/IETF_language_tag)**.
