## Escaping
You may have noticed that if you try to type a tag in HTML, it make it the tag instead of displaying it. To bypass this, we can use ***escaping***.

Escaping is when you use another character or set of characters to represent another one, or prevent a character from applying special properties. In HTML, escaping is done with an ampersand, the code for the character, and a semicolon.

There are only a few characters you actually need to escape. They are listed below:

* **&** - **&amp;amp&semi;** (Used for escaping, stands for **amp**ersand)
* **;** - **&amp;semi&semi;** (Used for escaping, stands for **semi**colon)
* **<** - **&amp;lt&semi;** (Used for tag definitions, stands for **l**ess **t**han)
* **>** - **&amp;gt&semi;** (Used for tag definitions, stands for **g**reater **t**han)
* **"** - **&amp;quot&semi;** (Used for attributes, stands for **quot**e or **quot**ation mark)

```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <pre>
&lt;!DOCTYPE html&gt;

&lt;html&gt;
  &lt;head&gt;
  &lt;/head&gt;

  &lt;body&gt;

  &lt;/body&gt;
&lt;/html&gt;
</pre>
  </body>
</html>
```
There is also &amp;nbsp&semi; which stands for **n**on-**b**reaking **sp**ace. This can also be used to trick the space trimming, however it is not recommended as it can cause display issues if used later in lines, as it doesn't allow line breaks either. For example:
```html
<!DOCTYPE html>

<html>
  <head>
  </head>

  <body>
    <h3>Using &amp;nbsp&semi;</h3>
    <p>Lorem&nbsp;ipsum&nbsp;dolor&nbsp;sit&nbsp;amet,&nbsp;consectetur&nbsp;adipiscing&nbsp;elit,&nbsp;sed&nbsp;do&nbsp;eiusmod&nbsp;tempor&nbsp;incididunt&nbsp;ut&nbsp;labore&nbsp;et&nbsp;dolore&nbsp;magna&nbsp;aliqua.&nbsp;Ut&nbsp;enim&nbsp;ad&nbsp;minim&nbsp;veniam,&nbsp;quis&nbsp;nostrud&nbsp;exercitation&nbsp;ullamco&nbsp;laboris&nbsp;nisi&nbsp;ut&nbsp;aliquip&nbsp;ex&nbsp;ea&nbsp;commodo&nbsp;consequat.&nbsp;Duis&nbsp;aute&nbsp;irure&nbsp;dolor&nbsp;in&nbsp;reprehenderit&nbsp;in&nbsp;voluptate&nbsp;velit&nbsp;esse&nbsp;cillum&nbsp;dolore&nbsp;eu&nbsp;fugiat&nbsp;nulla&nbsp;pariatur.&nbsp;Excepteur&nbsp;sint&nbsp;occaecat&nbsp;cupidatat&nbsp;non&nbsp;proident,&nbsp;sunt&nbsp;in&nbsp;culpa&nbsp;qui&nbsp;officia&nbsp;deserunt&nbsp;mollit&nbsp;anim&nbsp;id&nbsp;est&nbsp;laborum.</p>

    <h3>Not using &amp;nbsp&semi;</h3>
    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
  </body>
</html>
```
