There are many features in Chorus which use insert menus. The API allows to create your own by instantiating `InsertMenu` constructor, which looks like this: `InsertMenu(values)`, where `values` stands for an array of enums.

In this example, we are going to create an insert menu containing items, opened when a dot is typed in the area, and will insert the name of the selected item to the area content:   
```js
function onAreaTextChange(change, area) {
    if(change.inserted == '.') {
        var menu = new InsertMenu(getItems());
        menu.onSelect = function () {
            area.insertText(area.caretPosition, menu.selected);
        }
        var caretBounds = area.localCaretBounds;
        menu.layoutX = caretBounds.minX;
        menu.layoutY = caretBounds.minY;
        menu.show()
    }
}
```

# Custom members
To use custom values with an insert menu, you just need to pass an array of `InsertMenuMember`s to the `InsertMenu` constructor. A member can be instantiated this way: `new InsertMenuMember(name, icons)`, where `name` is the name displayed and `icons` is an optional array of `Image`s.
```js
var menu = new InsertMenu([
    new InsertMenuMember('Member 1', [new Image('1.png')]),
    new InsertMenuMember('Member 2'),
    new InsertMenuMember('Member 3', [new Image('3.png'), new Image('4.png')])
]);
```