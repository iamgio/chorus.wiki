**Disclaimer:** _This page is not going to explain every feature of the editor area since it would take too long as it inherits methods of [RichTextFX](https://github.com/FXMisc/RichTextFX)'s CodeArea. However, you can see a full list of its methods on its [Javadoc](http://fxmisc.github.io/richtext/javadoc/0.9.1/org/fxmisc/richtext/CodeArea.html) page._

In Chorus, the editor area is the most important part of the UI, as it's where the user interacts the most, and it's built by _paragraphs_ (lines).   
From the API, the active area is accessible by calling either `getArea()` or `getActiveTab().area`.

Here are some examples:
```js
area.text;
area.paragraphs;
area.getParagraph(index);
area.insertText(position, text);
area.replaceText(start, end, text);
area.deleteText(start, end);
area.saveFile();
area.refresh();
```

**IMPORTANT!** Do not call `setStyle` or `setStyleClass` since it would case errors during previews. Use `addStyleClass` instead.

# Custom highlighting

The API allows to highlight several parts of the area **in just one line of code**.   
Inside the `onHighlightUpdate(area)`, it is possible to call the `area.highlight(regex, styleClass)` method, which, given a RegEx, applies the style class to the matches.

**IMPORTANT!** The style class must be declared in an external stylesheet and assigned to the area.

**NOTE!** The method uses the Java RegEx engine, so that you'll be able to use features natively unsupported in JavaScript.

Example:

```js
function onTabOpen(tab) {
    loadStylesheet(new File('style.css', getFolder()), tab.area)
}

function onHighlightingUpdate(area) {
    area.highlight('(?<=abc)def', 'my-class')
}
```

**style.css**:

```css
.my-class {
    -fx-fill: red;
}
```

**Result:**   
![Result](https://i.imgur.com/iwwE4yb.png)   
Magic!


# Area events

It is possible to create listeners for every time the text is modified just by calling `addAreaEvent(action)`, where `action` is a function with two parameters: `change` and `area`, like this:

```js
addAreaEvent(function (change, area) {
    // Code here
})
```

`change` has some useful properties:
* `position` (int) - index where the change happened at
* `inserted` (string) - added text
* `insertionEnd` (int) - index where the insertion stopped at
* `removed` (string) - deleted text
* `removalEnd` (int) - index where the removal stopped at
