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

# Custom values
To do...