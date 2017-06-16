Here I will explain about `<click>`
It is similar to `<hover>`
# The Structure
The `click` structure is `<click type="x" value="y">Click here</click>`.

When you click `Click here`, the click event will be triggered.
Remember replace `x` to the type and `y` to the value you want.

# What is `type`?
There are 3 `type`
* `command` to run a command automatically when clicked
* `link` to open an url
* `changepage` to go to the page you want

# What is `value`?
With type `command`, the value should be `/somecommand` like normal and just replace the command to what you want. If you don't have the `/`, it will force player to chat that text.
 
With type `link`, the value is an url for sure. For example: `http://spigotmc.org`

With type `changepage`, the value is an page number such as 1,2,3,etc...