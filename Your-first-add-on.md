Let's create our first add-on for Chorus: go to `{chorus dir}/addons` and create a `.js` file named after your add-on's name (i.e. `myaddon.js`), now open it with any editor.

The first line must include:
```js
load(chorus_js_api)
```

`load` is a useful function included in Nashorn engine which allows to import external JS files.   
`chorus_js_api` is a constant which refers to the **newest API**. By default, it requires the client to have an internet connection. If you want your add-on to work offline, it is possible to download [lib.js](https://github.com/iAmGio/chorus/tree/master/src/assets/js/lib.js) locally, but please consider to work always with updated libraries.

Optionally, it is possible to define credits from inside the code by overriding `credits` value:

```js
credits = 'iAmGio'
```

# Development mode

If you're developing an add-on, consider enabling development mode by running the JAR executable with `-dev=true` as argument. Example:   
`java -jar chorus-x.y.z.jar -dev=true`

This will make you able to force-reload add-ons by typing `reload addon_name` from command line.
The reload will call `onDisable()`, reset global variables and call `onLoad()`. `onInit()` won't be called.

**IMPORTANT!** Remember to quit development mode when not needed, as it creates a new thread to read input.