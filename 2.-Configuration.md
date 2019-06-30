Chorus' API makes it easy to create Spigot-like configurations. Just call the `createConfig` and pass the content as a JavaScript map:

```js
function onLoad() {
    createConfig({
        'key1': 'value',
        'key2': {
            'int': 1,
            'string': 'abc'
        }
    })
}
```

Will generate the following:

```yml
key1: value
key2:
  int: 1
  string: abc
```

If the config already exists, `createConfig` will just load it.

After that, it is possible to get the config instance by calling `getConfig()`, which gives access to the following methods:   
`get(key)` - value as object   
`getInt(key)` - value as integer   
`getBoolean(key)` - value as boolean   
`getList(key)` - value as object list   
`getMap(key)` - value as string-to-object map   
`getKeys()` - set of keys   
`save(key, value)` - sets value and saves   
`setWithoutSaving(key, value)` - sets value and does not save   
`store()` - saves and reloads the configuration   
`reload()` - reloads the configuration   

**TODO:** add keys to settings window