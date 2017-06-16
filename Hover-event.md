Here I will explain more about using hover.
# What is hover?
Hover mean it all. When you hover on a text, it will show up a box with content at the cursor.
# Structure of a hover tag
The basic structure is `<hover type="x" value="y">Hover here</hover>`.

So when you hover on the `Hover here` text, it will trigger the hover event.
And you need to replace the x and y to the type and value you want. One more thing, `"` or `'` is the same. But remember using `"` or `'` is depended on the thing you block the whole text. For example you block whole text with `'` so the text inside must be `"` and vice-versa.

# What is `type`?
There are 3 type now:
* `text` for a normal text
* `achievement` for an achievement
* `item` to show up an item

# What is `value`?
Each type has it own value type.

With `text`, the value is like normal book's text. For example: `<a>Tooltip text</a>`. And of course, you can't put a hover inside another hover.

With `achievement`, the value is the achievement id listed in [http://minecraft.gamepedia.com/Achievements](http://minecraft.gamepedia.com/Achievements). For example, `theEnd2` is for `The End` achivement.

With `item`, the value is a text that follow the structure that plugin can read. That structure is like `id:5:1 amount:5 name:Golden-Apple lore:Lore-line-1 lore:Lore-line-2 enchant:DURABILITY:1 enchant:LUCK:1`. `id` is the id of item as in example is `5` and data value is `1`. If you don't want the data value, just write `id:5`. `amount` is the amount of item, just for fun. `name`,`lore`,`enchant` is easy to understand. Just remember, in `name` and `lore`, space will replace to `-`. And in `enchant`, the enchantment id can be found in: [https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)