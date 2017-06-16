# How to create a new book?
You just have to create a new `.yml` file in the `books` folder. And the file name will be the id of the book.
What to write in that file? Just take a look at the `example.yml` book and you will now how to write. Or you can take a look at the below.
# How to write a book.
First, let take a look at the yml structure of the book.

```
#Item's name
Name: "Example book"
#Book's title
Title: "Example book"
#Book's author
Author: "Example author"
#Item's lores
Lores:
- Example lore 1
- Example lore 2
Content:
#Page 1
    '1':
#line 1 using normal color code
      - "&aGreen text"
#line 2 normal too
      - "&c&lRed bold text"
#line 3 using plugin color code
      - "<cl0><l>Bold black text</l></cl0>"
#<br> to break-line and <hover> to listen hover event.
      - "<br><hover type='text' value='&bThis is a hover text'>&0Hover here to see a text</hover>"
#more <hover>
      - "<hover type='achievement' value='openInventory'><cl0>Hover here to see openInventory achivement</cl0></hover>"
      - "<hover type='item' value='id:1 amount:5 name:Test-item lore:a-lore lore:one-more-lore enchant:DURABILITY:2 enchant:LUCK:1'><cl0>Hover here to see an item</cl0></hover>"
#<click> to listen click event
      - "<click type='command' value='/help'>&0Click here to run a command</click>"
      - "<click type='link' value='http://spigotmc.org'><a>Click here to open an url</a></click>"
      - "<br><click type='link' value='http://spigotmc.org'><hover type='text' value='<b>Click here to open link</b>'><cl0>Hover and Click go together</cl0></hover></click>"
    '2':
      - "&cExample using template"
      - "{basicStats}"
      - "{faction}"
```
The structure is not really hard to understand right?

`Content` is for book's content of course. And in `Content`, if you want more pages, just add more `'3':` or `'4':`,... and then `-`,`-`,`-` for new line. You can break a line by using `<br>` too.
# Tag
It really easy to understand if you've learned HTML.
Howerver, I still explain for someone who haven't known yet.
There is a thing called "tag". I don't know how to explain about it. So I'll copy from google for you to easy imagine.
> A tag must have two parts, an opening and a closing part. For example, <html> is the opening tag and </html> is the closing tag. Note that the closing tag has the same text as the opening tag, but has an additional forward-slash ( / ) character. I tend to interperet this as the "end" or "close" character.

So in the example, they are `<cl0>` and `</cl0>`, `<l>` and `</l>`, `<hover ...>` and `</hover>`,...
# Function of each tag.
[Click here for more informations.](https://github.com/KickVN/BetterBooks/wiki/Tag-list)

# How it work?
The text between opening and closing tag is the real text. And that text will get the function from tags wraps it in. And you don't have to close a tag right after you open it. You only need to put a closing tag after the opening tag. It mean you can put many and many tags wrap each other.

For example `<a>Text</a>` will turn `Text` to green as `&a`. 

More example: `<l><a>Green Bold</a><b>Aqua Bold</b></l><c>Red without Bold</c> Normal` will make a complex text. Just test it and you will know how it works. 

Note: You still can use minecraft normal color code. But use tag is more convinient IMO.