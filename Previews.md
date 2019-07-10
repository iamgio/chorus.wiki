**NOTE!** You may need a basic knowledge of JavaFX to fully understand this guide.
***

Creating custom previews from JavaScript is pretty easy. A preview menu can be simply instantiated by calling the constructor `new PreviewMenu(title, image, controls, initFlow, flowsAmount)`
* `title` is a string representing the title on the top of the menu
* `image` represents the background of the preview. It can be either a relative string path or a `File` instance
* `controls` is an array of JavaFX text controls, such as text fields, text areas, spinners, etc
* `initFlow` is a `function(flow, index)` called every time the preview needs to be updated
* `flowsAmount` defines the initial amount of text flows. If not specified, it will be equals to the amount of controls.

Example:
```js
var textfield1 = new TextField(); // Represents javafx.scene.control.TextField
var textfield2 = new TextField();
var previewMenu = new PreviewMenu('My preview', 'image.jpg', [textfield1, textfield2], function (flow, index) {
   // ...
}, 2 /* in this case, this could be omitted */);
previewMenu.show();
```

Now we can work on `initFlow`. The first parameter, `flow` is an instance of a JavaFX `TextFlow`, which can be considered as a succession of `Text`s.

```js
function (flow, index) {
    flow.textAlignment = TextAlignment.CENTER; // We center the flow
    flow.layoutY = 50 + index * 30;            // We set the Y coordinate to 50 plus 30 for each index value
}
```

Well we have almost finished but, if you type anything, the preview won't update. It's because we haven't set bindings.

`PreviewMenu#bind` has two overloads:
* `bind(property, index)` - Takes a JavaFX property (i.e `textfield.textProperty()`) and flow index
* `bind(control, index)`  - Takes a JavaFX text control and flow index. Calls the previous method with `control.textProperty()` parameter

For more complex bindings, there is the `listen(property, action)` top-level function.

```js
var textfield1 = new TextField();
var textfield2 = new TextField();
var previewMenu = new PreviewMenu('My preview', 'image.jpg', [textfield1, textfield2], function (flow, index) {
    flow.textAlignment = TextAlignment.CENTER;
    flow.layoutY = 50 + index * 30;
});
previewMenu.bind(textfield1, 0);
previewMenu.bind(textfield2, 1);
previewMenu.show();
```

![Result 1](https://i.imgur.com/f7KRLDR.png)

Finally, make the preview actionable from a drop-menu button ([see wiki page](https://github.com/iAmGio/chorus/wiki/Drop-menus)):

```js
function onDropMenuOpen(type, menu) {
    if (type == 'previews') {
        menu.addButton('My preview', function (area, x, y) {
            var textfield1 = new TextField();
            var textfield2 = new TextField();
            var previewMenu = new PreviewMenu('My preview', 'image.jpg', [textfield1, textfield2], function (flow, index) {
                flow.textAlignment = TextAlignment.CENTER;
                flow.layoutY = 50 + index * 30;
            }, 2);
            previewMenu.bind(textfield1, 0);
            previewMenu.bind(textfield2, 1)
            previewMenu.layoutX = x;
            previewMenu.layoutY = y;
            previewMenu.show();
        })
    }
}
```

Now you may want to automatically insert selected text into one of the text fields. You can do this by setting its text value to the value of `getSelectedText()` inside of a `runLater` block:
```js
runLater(function() {
    textfield1.text = getSelectedText();
})
```

**NOTE!** `getSelectedText()` is a built-in function that gets text inside selection (if there is one). Otherwhise, it will return the string value hovered by the caret. Otherwhise, an empty string.

Let's play a bit with text flows:
```js
function (flow, index) {
    flow.textAlignment = TextAlignment.CENTER;
    flow.layoutY = previewMenu.image.background.height / 2 + 25 * (index - 1)
    flow.styleClass.add('my-text-flow');
    flow.styleClass.add('my-text-flow-' + index);
}
```

Remember to load [stylesheets](https://github.com/iAmGio/chorus/wiki/Stylesheets)!

```css
.my-text-flow .label {
    -fx-font-family: "Minecraft";
    -fx-font-size: 25;
}

.my-text-flow-0 {
    -fx-effect: dropshadow(gaussian, red, 10, 0, 0, 0);
}

.my-text-flow-1 {
    -fx-effect: dropshadow(gaussian, green, 10, 0, 0, 0);
}
```

![Result 2](https://i.imgur.com/cB1r6cc.png)

**IMPORTANT!** For text areas that generate a flow for each line, take a look at `generateFlowList(textArea, menu)` which returns a list of `TextFlow`s.