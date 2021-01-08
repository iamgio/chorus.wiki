Let's create our first add-on: head to `{chorus dir}/addons` and create a `.js` file named after your add-on's name (i.e. `myaddon.js`) and open it with any text editor.

> In order to keep every add-on's retrocompatibility down to Java 1.8, the engine is able to run **ES5 code only**.  
If you wish to manually add ES6 support (Java 1.9 and up), run the program with the `nashorn.args=--language=es6` argument.  

The first line must include:

```js
load(chorus_js_api);
```

`load` is a useful function included in Nashorn (the built-in engine Java uses to run JavaScript code) which allows to import external JS files.
`chorus_js_api` is a constant that refers to the API bundled in the application JAR.

Optionally (but highly recommended), define add-on information from code by overriding `credits`, `version`, `description` and `image`:

```js
credits = 'iAmGio';
version = '1.0'; // Should not be omitted
description = 'Sample add-on';
image = 'https://i.imgur.com/JQvUs7b.png'; // Will be resized to 64x64
```

This information will be shown in the 'My add-ons' view.