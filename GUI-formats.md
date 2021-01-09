It's possible to create custom formats that load a part of configuration and generate a GUI preview.

The API makes it easy, even if it behavior is pretty complex.

First of all, define a `GUIFormat` object, which constructor is `GUIFormat(getName, getRows, getItems)`. All of these parameters are functions which take a `map` parameter, that contains the keys of the selected part of the configuration.

While `getName` returns a string and `getRows` returns an integer, `getItems` returns a list of `GUIFormatItem`, which constructor is: `GUIFormatItem(position, item, meta)`.
* `position` is an instance of `GUIFormatPosition` which takes either a slot number, or a x and y.
* `item` is the string name of item (or even ID on 1.12); examples: `bed`, `WOOL`, `iron door`, `acacia_boat`, `131`.
* `meta` is an integer representing the meta value of the item, works on 1.12 only.

Finally, enable the format by calling `format.setActive(name)`, where `name` is used to recognize the format in case any error occurs (e.g. _ChestCommands_).

You can take a look at this sample [add-on](https://github.com/iAmGio/chorus-addons/blob/master/chest-commands/chest-commands.js) that adds support for ChestCommands.

![Example](https://i.imgur.com/IuGAe4d.png)