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
```

Now we can work on `initFlow`. The first parameter, `flow` is an instance of a JavaFX `TextFlow`, which can be considered as a succession of `Text`s.

```js
function (flow, index) {
    flow.textAlignment = TextAlignment.CENTER; // We center the flow
    flow.layoutY = 50 + index * 30;            // We set the Y coordinate to 50 plus 30 for each index value
}
```

![Result 1](https://i.imgur.com/f7KRLDR.png)


**TODO**