## Images
To add an image, you need to first get a link to that image. If you search google something, say "Bird in the winter," and go to the <u>[images tab](https://www.google.com/search?q=Bird+in+the+winter&tbm=isch)</u>, you will see a list of images.

The easiest way to get the image link is to **right click** the image and click the "Open image in new tab" option.

From there, go to the top of the tab and select the text in the url bar. Then hold the `Ctrl` key (the ⌘ Command key on mac) and tap `C`. Release the Ctrl/Command. Now, the url to the image is copied to your clipboard.

Now, you can put it into the `<img>` tag.

Images in html can't have text inside of them, so there will be no end tag for `<img>`, just like how `<br>` works.

To add an image to html, you set the `src` attribute to the image url. You can "paste" in the url by holding the Cmd/Ctrl key and tapping `V`. Here is an example of an image:
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <img src="https://www.kaytee.com/-/media/Project/OneWeb/Kaytee/US/learn-care/wild-bird/5-reasons-to-feed-backyard-birds-in-winter/p_cadm-1118-wild-bird-blog.png">
  </body>
</html>
```
There is also ***alt text***. This is displayed if the image can't load, or read if a screen reader is being used. This is completely optional, however it can help people greatly.

To add alt text, you can just add the `alt` attribute to the image tag and type the text within it.
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <img alt="An image that definetely exists" src="https://url-that-does-not-exist.com/definetely-a-real-image.png">
  </body>
</html>
```
