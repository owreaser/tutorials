## Other useful properties
This is just going to be a list of some other useful properties.
* **background-image** - Sets the background of an element to an image. Images are imported like this: `background-image: url(https://path-to-image.com/img.png)`
* **border** attributes:
    * **border-color** - Changes the color of the border around an element. Also has varieties for all four directions.
    * **border-width** - Changes the thickness of the border walls. Also has varieties for all four directions.
    * **border-style** - Changes the type of line around a border. Valid values:
        * none
        * dotted
        * inset
        * outset
        * dashed
        * double
        * solid
        * groove
* **text-align** - Changes the horizontal align of text. Valid values:
    * center
    * left
    * right
    * justify (Makes each line go all the way across, otherwise functions like left align)
* **opacity** - Changes the opacity of an element. Value range: 0-1.
* **pointer-events** - Changes how to handle clicks.
    * none - Prevents the element from realizing that the mouse is over it. Prevents any hover effects and click events.
    * bounding-box - Default value, mouse events work.
* **user-select** - Allows the user to select the text, with mouse, Ctrl+A, etc.
    * none - Prevents the text (or whatever) from being selected by any means.
    * all - Allows the text to be selected through all normal means.
* **width** - Allows changing of the width of an element. Only works for certain elements with `block` display, which means that they take up a line to themselves, such as `p`, `div`, and `h1`.
* **height** - Same as width but for height.
* **border-radius** - Curves the corners a specified amount.