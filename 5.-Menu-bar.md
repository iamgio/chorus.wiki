Prefer menu bar over drop menu? Chorus' API supports that too.   
`createMenuBarButton(name, id)` will create a button on the menu bar and return its instance. Note that `id` is optional and, if not specified, will take the value of `name`.

```js
function onInit() {
    var menu = createMenuBarButton('Hello', 'hello');
}
```

However, there are no sub-buttons. They can be added by calling its `addButton(text, action, combination)` function, where `combination` is optional.

```js
function onInit() {
    var menu = createMenuBarButton('Hello', 'hello');
    menu.addButton('World', function () {
        print('Hello, world!');
    })
}
```

![Menubar](https://i.imgur.com/2BiV4XK.png)

Want to get instance of an existing button? Call `getMenuBarButton(id)` (built-in IDs are `file`, `edit` and `help`).

We can also set an accelerator (key combination) for the button by instantiating a `KeyCombination` this way:
`new KeyCombination(key, modifiers)`, where:
* `key` is the main key required to trigger the combination as a string, e.g `A`, `J`, `UP`, etc
* `modifiers` can be a string (1 modifier) or an array (1+ modifiers) containing key modifiers such as `shift`, `control` (or `ctrl`) and `alt`.

Final example:

```js
function onInit() {
    var menu = createMenuBarButton('Hello', 'hello');
    menu.addButton('World', function () {
        print('Hello, world!')
    }, new KeyCombination('J', ['control', 'shift']))
}
```