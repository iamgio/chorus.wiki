Let's create our first add-on for Chorus: go to `{chorus dir}/addons` and create a `.js` file named after your add-on's name (i.e. `myaddon.js`), now open it with any editor.

Unfortunately, the engine is able to run ES5 code only.
 
The add-ons always use the **newest API** available. By default, it requires the client to have an internet connection.

Optionally, it is possible to define add-on info from inside the code by overriding their values:

```js
credits = 'iAmGio';
version = '1.0'; // Should not be omitted
description = 'Sample add-on';
image = 'https://i.imgur.com/JQvUs7b.png'; // Will be resized to 64x64
```

This information will be shown in the 'My add-ons' view.