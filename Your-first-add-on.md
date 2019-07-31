Let's create our first add-on for Chorus: go to `{chorus dir}/addons` and create a `.js` file named after your add-on's name (i.e. `myaddon.js`), now open it with any editor.

Unfortunately, the engine is able to run ES5 code only.

The first line must include:
```js
load(chorus_js_api);
```

`load` is a useful function included in Nashorn engine which allows to import external JS files.   
`chorus_js_api` is a constant which refers to the **newest API**. By default, it requires the client to have an internet connection. If you want your add-on to work offline, it is possible to download [lib.js](https://github.com/iAmGio/chorus/tree/master/src/assets/js/lib.js) locally, but please consider to work always with updated libraries.

Optionally, it is possible to define add-on info from inside the code by overriding their values:

```js
credits = 'iAmGio';
version = '1.0'; // Should not be omitted
description = 'Sample add-on';
image = 'https://i.imgur.com/JQvUs7b.png'; // Will be resized to 64x64
```

This information will be shown in the 'My add-ons' view.