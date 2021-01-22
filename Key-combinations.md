There are several features in the API which support key combinations.
It's possible to define a combination this way: `new KeyCombination(key, modifiers)`, where:
* `key` is the main key required to trigger the combination as a string, e.g `A`, `J`, `UP`, etc
* `modifiers` can be a string (1 modifier) or an array (1+ modifiers) containing key modifiers such as `shift`, `control` (or `ctrl`) and `alt`.

Example:
```js
const combination = new KeyCombination('I', ['ctrl', 'shift']);
```