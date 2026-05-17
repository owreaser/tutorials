## Inline Styles
### Basic CSS info
CSS, or **C**ascading **S**tyle **S**heets, is an extension to HTML that allows you to change properties of elements, such as text color, background image, font size, and much more.

To define some CSS, you first have to add a `style` tag. This is usually done in the `head` element at the top of the document, as by itself, it doesn't add any text or whatever to the webpage.

### Defining classes
Classes can be named anything, as long as it is at least one character, where the first character is a letter, upper or lower case, and the rest of the characters are any alphanumeric character or underscores.

In the style tag, to define a class, you first have to type a full stop (period), and then the name of the class. After that, you put a pair of curly brackets, where inside will be the attributes for that class.

Example:
```css
.titleText {}
.orangeBackground {}
```
In CSS, to write comments, you start with a slash and an asterisk (`/*`). Inside of that, you can type the comment. It can span across multiple lines. Then, after that, to end the comment, you type the same thing in reverse, so an asterisk and a slash (`*/`).
```css
/* This is a comment */
.this_is_a_class {}
```

### Class attribute
All tags have the `class` attribute. This will make it so that any styles inside a class will be applied to that element. You can have multiple classes assigned to the same element by separating them by a space, for example `class="greenText blackBackground"`.

The styles "cascade," which means that they apply to all elements inside the element with the class, unless they are overwritten.